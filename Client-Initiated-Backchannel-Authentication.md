### CIBA

#### Configuration

###### oxAuth Json Configuration

This is the list of new properties or some others that have to be considered whenever CIBA should be deployed.

| Property | Values | Description |
|----------|--------|-------------|
| backchannelClientId | | Client identificator that will be used to process all CIBA requests |
| backchannelRedirectUri | | Url used to process the callback once the authentication/authorization is done |
| backchannelAuthenticationEndpoint | | CIBA Endpoint used to initiate the authentication/authorization flow using CIBA flow. |
| backchannelDeviceRegistrationEndpoint | | CIBA Endpoint used to associate a device with a people entry. This device would be used to process all authentications/authorizations steps |
| backchannelTokenDeliveryModesSupported | poll ping push | Token delivery modes that could be supported in the authentication server. It could depend on the CIBA flow. |
| backchannelAuthenticationRequestSigningAlgValuesSupported | RS512 ES256 ES384 ES512 ES512 PS256 PS384 PS512 | Signing algorithms supported to process authentication requests. |
| backchannelUserCodeParameterSupported | true false | It defines whether authorization server will accept or not User Code parameter in the CIBA authentication/authorization flow |
| backchannelBindingMessagePattern | *regex* | This is a regex used to validate the content in the binding_message parameter sent by the client. |
| backchannelAuthenticationResponseExpiresIn | | Default limit time used to process the authentication response. |
| backchannelAuthenticationResponseInterval | | Default interval recommended to the client to call to the /token endpoint to verify whether client has answered or not. |
| backchannelLoginHintClaims | inum uid mail | Determines which value is going to be shared by the client to identify his client. |
| cibaEndUserNotificationConfig | | This property contains a set of other properties related to Firebase configuration. It could be gotten from the Firebase console. One of the fields *notificationKey* must be put encrypted, therefore it is highly recommended to use oxTrust to put this value. |
| grantTypesSupported | | There is a new grant type for this implementation and according to the specifications, this must be *urn:openid:params:grant-type:ciba* |
| dynamicGrantTypeDefault | | There is a new grant type for this implementation and according to the specifications, this must be *urn:openid:params:grant-type:ciba* |

###### Client CIBA attributes

These attributes were added to process all CIBA requests per client.

| Attribute | Description |
|--|--|
| oxAuthBackchannelAuthenticationRequestSigningAlg | Signing algorithm used to process requests received in /bc-authorize endpoint as JWT |
| oxAuthBackchannelClientNotificationEndpoint | Client endpoint that is used by ping and push modes to deliver messages depending the case. |
| oxAuthBackchannelTokenDeliveryMode | Defines the flow that will be used by the client, this value is one of the supported modes configured in the oxAuth json property *backchannelTokenDeliveryModesSupported* |
| oxAuthBackchannelUserCodeParameter | Defines whether this client will be able to sent a User Code or not. |
