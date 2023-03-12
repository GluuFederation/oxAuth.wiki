# 1. Previous steps for certification.

In order to `certify`, some modifications must be made to the `configuration`.

## 1.1. Adding and enabling of custom scripts for client registration.

The `trustedClient` and `includeClaimsInIdToken` fields must be initialized to `true`.

![img](https://user-images.githubusercontent.com/86965029/224522912-7fb69086-bb49-40d1-8102-c135d44eb32c.png)

Be sure to `activate` the `custom script`, as it says in point 4.

![img_12](https://user-images.githubusercontent.com/86965029/224522956-97e78644-96fb-4771-85fe-df7fdb831feb.png)

This is the `custom script` to add.

```
from org.gluu.model.custom.script.type.client import ClientRegistrationType
import java

class ClientRegistration(ClientRegistrationType):
    
    def __init__(self, currentTimeMillis):
        self.currentTimeMillis = currentTimeMillis

    def init(self, customScript, configurationAttributes):
        print "Client registration. Initialization"
        print "Client registration. Initialized successfully"
        return True   

    def destroy(self, configurationAttributes):
        print "Client registration. Destroy"
        print "Client registration. Destroyed successfully"
        return True   
    
    def createClient(self, registerRequest, client, configurationAttributes):
        print "Client registration. CreateClient method"
        client.setTrustedClient(True);
        client.setIncludeClaimsInIdToken(True);
        print "Client registration. Set True in TrustedClient and IncludeClaimsInIdToken"
        return True

    def updateClient(self, registerRequest, client, configurationAttributes):
        print "Client registration. UpdateClient method"
        return True

    def getApiVersion(self):
        return 11

    def getSoftwareStatementHmacSecret(self, context):
        return ""

    def getSoftwareStatementJwks(self, context):
        return ""
```

Once added, it should look like the following image.

![img_3](https://user-images.githubusercontent.com/86965029/224523121-c5d36f2a-2431-4be0-b8e4-802438923d78.png)

## 1.2. Create a test person with all the necessary data required for certification.

A test `person` must be `created` for use in certification testing.

![img_10](https://user-images.githubusercontent.com/86965029/224523276-369d59e8-d676-4807-9da1-463e83caf54a.png)

Data to be entered:

```
Username:                   test_user
First Name:                 Gluu
Display Name:               Gluu Test User
Last Name:                  Test User
Email:                      test_user@test.org
Password:                   test_user_password
Confirm Password:           test_user_password
User Status:                active
Birthdate:                  06.01.1983
Country:                    US
Email Verified:             True
Gender:                     male
Last Updated:               2023-03-06 12:30:00
Locale:                     en-US
Middle Name:                Test
Nickname:                   test_user
Organization:               Gluu, Inc.
Phone Number Verified:      True
Picture URL:                http://www.jans.org/wp-content/uploads/2012/04/mike3.png
Preferred Language:         en_US
Preferred Username:         test_user
Profile URL:                http://www.mywebsite.com/profile
Time zone info:             America/Chicago
Website URL:                https://gluu.org
Home Telephone:             (512) 516-2413
Mobile Telephone Number:    (512) 516-2413
```

## 1.3. OxAuth Configuration

To configure `OxAuth` you must go to this section as shown in the image:

![img_11](https://user-images.githubusercontent.com/86965029/224523604-3bb20328-12ab-4e2f-8ad0-ed19e932fecc.png)

And when you finish your configuration, proceed to save your changes by clicking on the `Save Configuration` button:

![img_13](https://user-images.githubusercontent.com/86965029/224523651-ec06e1d4-d53f-4a8a-a814-3e7156c49d12.png)

### 1.3.1. Set `rejectJwtWithNoneAlg` to `false`.

![img_15](https://user-images.githubusercontent.com/86965029/224523710-657c4838-793a-4560-94f5-238e0351b9f3.png)

### 1.3.2. Set `defaultSubjectType` to `public`.

**IMPORTANT NOTE:** This configuration should only be applied for the test case: **Dynamic OP** (`oidcc-dynamic-certification-test-plan`) -> `oidcc-ensure-redirect-uri-in-authorization-request`.

![img_16](https://user-images.githubusercontent.com/86965029/224523839-b452a934-329b-4f13-9b19-5fc6ed4df2d8.png)

## 1.4. Enable by default the following scopes.

To enable a default scope, you must search for the scope and set the `Default scope` field to `true` and
update by pressing the `Update` button, as shown in the following image:

![img_14](https://user-images.githubusercontent.com/86965029/224523879-3809a146-1ea5-472a-8bd0-8db649376f9a.png)

The scopes that must be enabled by default are:

- `profile`
- `email`
- `address`
- `phone`

## 1.5. Key Rotation Test Case.

![img_17](https://user-images.githubusercontent.com/86965029/224523966-393353ab-08e8-4fd2-aedd-e0ef12fd8335.png)

To rotate the keys you can use the following script: [Key Regeneration Script](https://github.com/GluuFederation/community-edition-setup/tree/master/tools/key_regeneration)

# 2. Certification report 2023-03

## 2.1. Issues resolved.

During this certification process, the following `issues` were found:

- [Change response status 200 (Ok) by 201 (Created) for Client Registration](https://github.com/GluuFederation/oxAuth/issues/1780)
- [The birthdate does not contain the correct format](https://github.com/GluuFederation/oxAuth/issues/1789)
- [When trying to get a claims name, oxAuth does not return it](https://github.com/GluuFederation/oxAuth/issues/1793)
- [Error in nonce validation](https://github.com/GluuFederation/oxAuth/issues/1795)
- [Fix: kid not found when checking the JWT](https://github.com/GluuFederation/oxAuth/issues/1797)
- [Fix: Client registration error when sector identifier is bad](https://github.com/GluuFederation/oxAuth/issues/1799)
- [Fix: Error in authorization endpoint when request_uri is passed with JWT and contains response_mode: form_post](https://github.com/GluuFederation/oxAuth/issues/1801)
- [Fix: Change invalid_claims_redirect_uri to invalid_client_metadata when registering a client with initiate_login_uri](https://github.com/GluuFederation/oxAuth/issues/1803)

## 2.2. Certified profiles.

The profiles that were certified were:

- **Basic OP**: https://www.certification.openid.net/plan-detail.html?plan=V3cZ2tZoAuSUh&public=true
- **Implicit OP**: https://www.certification.openid.net/plan-detail.html?plan=jeoOfTtRrT6Uu&public=true
- **Hybrid OP**: https://www.certification.openid.net/plan-detail.html?plan=f5feyFV9Ioe5Z&public=true
- **Config OP**: https://www.certification.openid.net/plan-detail.html?plan=Dw9MtuUnhTMEr&public=true
- **Dynamic OP**: https://www.certification.openid.net/plan-detail.html?plan=jWo4LCaJMouVR&public=true
- **Form Post OP**: 
  - **Basic OP**: https://www.certification.openid.net/plan-detail.html?plan=AKEzxVuxuWx0U&public=true
  - **Implicit OP**: https://www.certification.openid.net/plan-detail.html?plan=0pshqSwr6N77G&public=true
  - **Hybrid OP**: https://www.certification.openid.net/plan-detail.html?plan=YXNa2Uz3Jl7Dm&public=true
- **3rd Party-Init OP**: https://www.certification.openid.net/plan-detail.html?plan=h7vmfQWBeWomS&public=true

