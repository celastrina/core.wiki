# Framework Architecture
Celastrina consists of 8 key concepts at its core: a Resource Manager, Permission Manager, Property Manager, Sentry, Configuration, Context, a Base function, and Add-Ons. The base function enforces a basic lifecycle for all Celastrina function types while the Configuration maintains the core concepts in memory throughout the lifecycle of the function. These in-memory concepts help increase run-time performance. Resources and Properties are lazy-loaded and cached outside the context of a request to maintain speed of access to crucial run-time configuration.

### Technology Stack
The internal technology stack for Celastrina.

![Architecture Stack](https://github.com/celastrina/core/blob/main/wiki/images/architecture_stack.png)

### Architecture Framework
A typical microservices application in Celastrina on Azure.

![Architecture Framework](https://github.com/celastrina/core/blob/main/wiki/images/architecture_framework_api.png)

Celastrina was written using pure JavaScript, ECMAScript 6+, with type safety enforced at edit/unit-test time using JSDoc. It was a deliberate decision to NOT use Typescript as Celastrina routinely takes advantage of JavaScript’s variant abilities. There is no intention on migrating to TypeScript and IMHO, if you want type-safety you should probably be using C# or Java!

## Resource Manager
The resource manager (ResourceManager) manages the resource identities, or resource authorizations, for services outside your function. Accessing Azure services like App Config, or Key Vault require some form of Identity. Celastrina allows for “boot-time” configuration and run-time lazy-loading of these authorizations through the resource manager.

Azure provides for 2 primary means of identity across its platform services: Managed Identities (system or user), and Application Identities. Of course, you can also perform actions as an end-user via and AD/B2C authentication and RBAC roles but we’ll discuss that more later in this document.

The Celastrina Resource Manager supports resource identities through the concept of a resource ID, seen in the example below as “${resource_id}”. Resource ID’s are named after the applications the represent. In the case of an App Registration Resource, the ID is the client_id of the application registration. In the case of an managed identities, the ID is a special string “celastrinajs.core.system.managed.identity”, found at MANAGED_IDENTITY.

For the most part, the resource ID is optional and Celastrina defaults the managed identity resource ID. This is due to the fact that this is the intended architecture of the framework. Celastrina assumes that managed identities will be minimally used between your function and an App Configuration service. This is highly recommended as using an App Registration between the 2 has a perceived higher security impact IMHO.

The figure below depicts the intended security architecture for a Celastrina application.

![Architecture Security](https://github.com/celastrina/core/blob/main/wiki/images/architecture_security.png)

The resource name is the Azure Resource name, typically following a URL naming convention

### Using the Resource Manager in code:

```
// Getting a token from a resource
let _resourceManager = context.authorizations;
let _resource = await _resourceManager.getResource("${resource_id}");
let _token = await _resource.getToken("${resource_name}");

// Getting a token from a resource directly via the function context
let _token = await context.getAuthorizationToken("${resource_name}", "${resource_id}");

// Returns the Managed Identity resource authorization
let _resource = await _resourceManager.getResource();
let _resource = await _resourceManager.getResource(ManagedIdentityResource.MANAGED_IDENTITY);

// Returns an App Registration Identity resource authorization
let _resource = await _resourceManager.getResource("eaa8e8fb-7b8f-4da0-952b-05e7b9ff40f6");

// Returns an authorization (JWT) token for Microsoft Graph
let _token = await _resource.getToken("https://graph.microsoft.com");
```

For performance, the resource manager will cache tokens generated, monitoring the expiration on-request and refreshing them as needed. There is a skew property of a ResourceAuthorization that allows you to adjust approximately when around the expiration time the token is refreshed.

### Advanced Resource Management
Celastrina defaults to the internal ResourceManager during boot-strap of the Configuration. You can override the default behavior by extending the ResourceManager and setting it in-code in your configuration at run-time.

```
class MyResourceManager extends ResourceManager {
     constructor() {
          super();
     }

    /**
     * @param {_AzureFunctionContext} azcontext
     * @param {Object} config
     * @return {Promise<void>}
     */
    async initialize(azcontext, config) {
        // Do some custom stuff at start-up here.
    }
}

const _config = new Configuration("MyFunctionWithCustomResourceManager");

_config.setValue(Configuration.CONFIG_RESOURCE, new MyResourceManager());
```

You can also create a custom AttributeParser to populate the CONFIG_RESOURCE value from JSON during boot-strap.

### Resource Authorizations
As stated above, the ResourceManager manages instances of ResourceAuthorization. There are two implementations of resource authorizations included with Celastrina: ManagedIdentityResource and AppRegistrationResource.

#### Managed Identities
ManagedIdentityResource represents the managed identity configured for the Azure Function. This can either be a System Managed, or User Managed identity.

Celastrina will detect and automatically create the ManagedIdentityResource on boot-strap if the IDENTITY_ENDPOINT environment variable is present so no further configuration is required for this type.

```
process.env["IDENTITY_ENDPOINT"];
```

IDENTITY_ENDPOINT is set automagically by the Azure Function on start-up when you enable an Identity in your function config.

#### User Managed Identities
Azure allows you to configure multiple User managed identities for an Azure function. You may assign a resource a user identity through a principal mapping.

```
const _config = new Configuration("MyFunctionWithCustomResourceManager");
let _managedIdentity = _config.resources.getResource(); // Defaults to the managed identity

let _principalId = "d2e9887e-9446-449f-8243-afcffdf071ae";
let _resource = "https://vault.azure.net";
_managedIdentity.addResourceMapping(_principalId, _resource);

// or via an mapping object
_managedIdentity.addResourceMappingObject({principal: _principalId, resource: _resource});
```

Once mapped, the ManagedIdentityResource with check for a mapping by the resource name, is available, the principal will then be used as a URL parameter “principal_id” when calling the IDENTITY_ENDPOINT. This is an important note, Celastrina only supports the principal_id when using user managed identities. Please visit https://docs.microsoft.com/en-us/azure/cosmos-db/how-to-setup-rbac#role-assignments for more information.

### App Registrations
An AppRegistrationResource is a resource authorization allows for using a client id and secret and leveraging resources as an Application registers with Azure AD.

A Quick note about app registrations and why I love them, but use the cautiously. Obviously they are great for configuration. Its fairly straight forward to add a single RBAC role of an application to a PaaS service, as apposed to a mess of spaghetti-config when using managed identities across your environment. This being said, Its also a nightmare when a client secret must be revoked and your whole stack comes to a screeching halt. This being said, there are ways to minimize this impact with primary and secondary keys, which is helpful, but still a daunting task. I prefer to use the app registration deeper in my environment, away from the perimeter services like APIM and Azure functions, where there is a higher possibility of compromise. So, IMHO, I choose to use managed identities at the perimeter retrieving client secrets from Azure App Config and Azure Key Vault to talk to my middle-ware and storage services. Celastrina supports this well and you will read more on this in the Property Manager section.

There are 2 ways to configure an AppRegistrationResource, 1 in-code, or 1 through JSON configuration. You can add one in your runtime using the resource manager. If doing it in-code, its best to use the afterInitialize life-cycle function on the Configuration. This will ensure the addition is only done when Celastrina bootstraps, and not every time a call is made to your function. This will also ensure the ResourceManager and ProperyManager are configured and ready for use:

```
class MyCustomConfiguration extends Configuration {
    /**
     * @param{string} name
     * @param {(null|string)} property
     */
    constructor(name, property) {
        super(name, property);
    }

    /**
     * @param {_AzureFunctionContext} azcontext
     * @param {PropertyManager} pm
     * @param {ResourceManager} rm
     * @return {Promise<void>}
     */
    async afterInitialize(azcontext, pm, rm) {
        // You can do something fancy with the promises that get properties
        let _appreg = new AppRegistrationResource(await pm.getProperty("app_client_id"),
                                                  await pm.getProperty("app_authority"),
                                                  await pm.getProperty("app_tenant"),
                                                  await pm.getProperty("app_secret"));
        // adding to resource manager
        await rm.addResource(_appreg);
    }
}

class MyFunction extends JSONHTTPFunction {
    constructor(config) {
        super(config);
    }

    async _post(context) {
        let _token = await context.getAuthorizationToken("${resource_name}", "${client_id}");
    }
}

module.exports = new MyFunction(new MyCustomConfiguration("My Function Name"));
```

From there on you can access your app registration resource by its client_id in your life-cycle code. Lets walk through briefly what each argument in the AppRegistrationResource is:

Name	Type	Description
id	string	Also known as the client_id, the ID is the Client ID assigned to your app registration in azure when it was create. This value is typically a UUID string.
authority	string	This is the URL that authorizes assertions for this app registration. You can get this from the well-known configuration in OpenID.
tenant	string	The tenant UUID for your Azure tenant.
secret	string	One of the client secrets assigned to the app registration.
skew	number	(OPTIONAL) The clock skew allowed before refreshing the token.

The other option for creating an app registration is in the core JSON configuration:

```
{
    "configurations": [
        {
             "_content": {"type": "application/vnd.celastrinajs.config+json;Core"},
             "resources": [
                 {
                     "_content": {"type": "application/vnd.celastrinajs.config+json;AppRegistrationResource"},
                     "id": "client_id",
                     "authority": "authority_url",
                     "tenant": "tenant_id",
                     "secret": "super_special_secret"
                 }
             ]
        }
    ]
}
```

You will learn more about the JSON configuration for your function later in this document.

### Token Credentials and Azure
Microsoft maintains a TokenCredential framework in @azure/identity for use across its library components. This was intended for use with MSAL libraries. To accommodate managed identities, user identities, AND application identities Celastrina has not embedded MSAL into its core system, however, the ResourceManager does support token credentials, used my most Microsoft Azure libraries. The following is an example of using TokenCredential with Cosmos:

```
const {LOG_LEVEL, Configuration} = require("@celastrina/core");
const {HTTPAddOn, JSONHTTPContext, JSONHTTPFunction} = require("@celastrina/http");
const {CosmosClient} = require("@azure/cosmos");

"use strict";

class TestFunction extends JSONHTTPFunction {
    constructor(config) {super(config);}
    
    async _post(context) {
        // Get the token credential for use with Cosmos
        let _tc = await context.authorizations.getTokenCredential();
        // Pass the credential into cosmos
        let _csmdbc = new CosmosClient({aadCredentials: _tc, endpoint: "https://mydb.documents.azure.com:443/"});
        let _item = _csmdbc.database("celastrina.js.demo").container("demo.container").item("unique_id", "partition_key");
        let _value = await _item.read();
       
        if(_value.statusCode !== 404)
            context.send({value: _value.resource});
        else 
            context.send({value: "Not found."}, 404);
        context.done();
    }
}

const _config = new Configuration("TestFunction");
_config.setAuthorizationOptimistic(true);

const _httpConfig = new HTTPAddOn();
_config.addOn(_httpConfig);

module.exports = new TestFunction(_config);
```

Cosmos, or any consuming library, will request a token at runtime via the TokenCredential interface method getToken(resource). Most Azure libraries expect MSAL style authorizations leveraging “/.default” resource names, which managed identities don’t support at the time of this writing. To account for this, the ManagedIdentityResource will strip off the “/.default” as resource request are received.

### Advanced Resource Authorizations
While Celastrina supports managed identities and app registrations, there are many other 3rd party resources outside azure that you may desire secure integration with. To do so, you can simply extend and create your own ResourceAuthorization and implement the _resolve method:

```
class MyResourceAuthorization extends ResourceAuthorization {
    constructor(id, skew = 0) {
        super(id, skew);
    }

    /**
     * @param {string} resource
     * @return {Promise<_CelastrinaToken>}
     * @private
     */
    async _resolve(resource) {
        // Do the stuff you need to do to get a token...
        return {resource: resource, token: "some token", expires: moment().add(30, "minutes")};
    }
}
```

The the example above, the “resource” is the unique name of the resource you are trying to acquire a token for, such as the resource URL’s used by azure, but can be any string. The response object is as follows:

Name	Type	Description
resource	string	The name of the resource this token is for.
token	string	The security token.
expires	moment.Moment	The moment in which the token expires.

Once created you can programmatically add this resource as demonstrated above or you can create a custom AttributeParser to load it from JSON configuration.

## Property Manager
The property manager provides a means to access and cache properties for your application. The property manager supports all common JavaScript data types and has provisions for accessing Azure App Config feature flags and vault references.

The PropertyManager provides accessors for the following types:

|Function	|Type	|Description|
|---------------|-------|-----------|
|getProperty	|string	|Returns the raw property value from the source.|
|getBoolean	|boolean	|Converts a string property into a Boolean where “true” is true, anything else if false.|
|getDate	|Date	|Converts a string property into a Date.|
|getNumber	|number	|Converts a string property into a Number.|
|getObject	|Object	|Converts a string property into an Object via JSON.parse.|
|getRegExp	|RegExp	|Converts a string property into a regular expression.|
|getTypedProperty	|*	|Converts a string property to a specified type using a type name.|
|convertObject	|Object	|Converts a string property to an object using a supplied factory function.|

All the getter methods are Promised based and take an optional defaultValue that gets returned if the property specified is undefined or null.

```
// Returns myDefaultValue if not resolveable.
let _value = await context.properties.getProperty("property-name", "myDefaultValue");

// OR

// Returns null if not resolvable
let _value = await context.properties.getNumber("property-name"); 
```

The convertObject function is a bit more exotic, accepting a factory function with the signature function(string):Object.

```
function createMyCustomObject(_property) {
    // Do something to create your object from a string.
    return new YourNewObject();
}

// Pass in your factory method
let _value = await context.properties.convertObject("property-name", createMyCustomObject);

// OR

// Can still use the defaultValue as well.
let _value = await context.properties.convertObject("property-name", createMyCustomObject, new DefaultObject());
```

The string value from the property will be passed in to your factory method where you can convert it to what ever object you want.

## Application Settings Properties
By default, Celastrina uses the AppSettingsPropertyManager. This is a direct wrapper around