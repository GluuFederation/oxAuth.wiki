



**/opt/gluu/jetty/oxauth/logs/oxauth_script.log**
```
2021-02-25 15:20:54,823 INFO  [qtp413601558-17] [org.gluu.service.PythonService$PythonLoggerOutputStream] (PythonService.java:243) - modifyResponse invoked
2021-02-25 15:20:54,824 INFO  [qtp413601558-17] [org.gluu.service.PythonService$PythonLoggerOutputStream] (PythonService.java:243) - No refresh token parameter. Put original claim - claim1=value1
2021-02-25 15:20:55,035 INFO  [qtp413601558-17] [org.gluu.service.PythonService$PythonLoggerOutputStream] (PythonService.java:243) - RT1 hashed code: 3e5aa58c15cf5c382dce9033c0a2d9e1164dc4bbaf557c4cf512f26ddfba321e
2021-02-25 15:20:55,793 INFO  [qtp413601558-17] [org.gluu.service.PythonService$PythonLoggerOutputStream] (PythonService.java:243) - modifyResponse invoked
2021-02-25 15:20:55,795 INFO  [qtp413601558-17] [org.gluu.service.PythonService$PythonLoggerOutputStream] (PythonService.java:243) - Refresh token: 5a80dffa-f96b-4b62-8f5b-c933b10cf513
2021-02-25 15:20:55,795 INFO  [qtp413601558-17] [org.gluu.service.PythonService$PythonLoggerOutputStream] (PythonService.java:243) - ClientId: 0008-525a95a3-5fe1-4ecf-878c-06f438e3f500
2021-02-25 15:20:55,816 INFO  [qtp413601558-17] [org.gluu.service.PythonService$PythonLoggerOutputStream] (PythonService.java:243) - grantId: 97650fac-aa45-4068-a35b-bf5aee261d57
2021-02-25 15:20:55,830 INFO  [qtp413601558-17] [org.gluu.service.PythonService$PythonLoggerOutputStream] (PythonService.java:243) - RT hashed code: 3e5aa58c15cf5c382dce9033c0a2d9e1164dc4bbaf557c4cf512f26ddfba321e
2021-02-25 15:20:55,830 INFO  [qtp413601558-17] [org.gluu.service.PythonService$PythonLoggerOutputStream] (PythonService.java:243) - valueFromAT: value1

```

```
#######################################################
TEST: authorizationCodeFlow
#######################################################
authenticateResourceOwnerAndGrantAccess: Cleaning cookies
authenticateResourceOwnerAndGrantAccess: authorizationRequestUrl:https://dluu.org/oxauth/restv1/authorize?response_type=code+id_token&client_id=0008-525a95a3-5fe1-4ecf-878c-06f438e3f500&scope=openid+profile+address+email+phone+user_name&redirect_uri=https%3A%2F%2Fdluu.org%2Foxauth-rp%2Fhome.htm&state=b3b84a89-93bf-43b1-b97d-97f967d9171d&nonce=4c7e063f-a7b3-4865-8183-da1d7399a42d
17:15:23.185 [main] ERROR com.gargoylesoftware.htmlunit.javascript.StrictErrorReporter - runtimeError: message=[An invalid or illegal selector was specified (selector: '*,:x' error: Invalid selector: :x).] sourceName=[https://dluu.org/oxauth/js/jquery-3.4.1.min.js] line=[2] lineSource=[null] lineOffset=[0]
authenticateResourceOwnerAndGrantAccess: sessionState:f6eb5c6f93a4e6dfdf961251e207fcd941fa4695fea9cae18fce288231b7caf6.ec2fea2e-c35a-4812-8fbe-d6f454281158
authenticateResourceOwnerAndGrantAccess: sessionId:469f56b5-13fd-45f1-b03f-9132a733aac1
-------------------------------------------------------
REQUEST:
-------------------------------------------------------
https://dluu.org/oxauth/restv1/authorize?response_type=code+id_token&client_id=0008-525a95a3-5fe1-4ecf-878c-06f438e3f500&scope=openid+profile+address+email+phone+user_name&redirect_uri=https%3A%2F%2Fdluu.org%2Foxauth-rp%2Fhome.htm&state=b3b84a89-93bf-43b1-b97d-97f967d9171d&nonce=4c7e063f-a7b3-4865-8183-da1d7399a42d

-------------------------------------------------------
RESPONSE:
-------------------------------------------------------
HTTP/1.1 302 Found
Location: https://dluu.org/oxauth-rp/home.htm#code=b52fa9ea-cfe2-45b7-b88a-040e6b969111&scope=openid+user_name+email&id_token=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJCMUYzLUFFQUUtQjc5OCIsImNvZGUiOiI4ZjkxYzcwNy1lODIwLTQwOWEtOGEwZS1lNmMwZjVjYzE2OTYiLCJhbXIiOlsiLTEiXSwiaXNzIjoiaHR0cHM6Ly9jZS1kZXY1LmdsdXUub3JnIiwibm9uY2UiOiI0YzdlMDYzZi1hN2IzLTQ4NjUtODE4My1kYTFkNzM5OWE0MmQiLCJzaWQiOiI4NzAyODQxMC1hMTY1LTRjNjEtOTA4Yy04NmY3ZTNmZWNjM2IiLCJveE9wZW5JRENvbm5lY3RWZXJzaW9uIjoib3BlbmlkY29ubmVjdC0xLjAiLCJhdWQiOiIwMDA4LTUyNWE5NWEzLTVmZTEtNGVjZi04NzhjLTA2ZjQzOGUzZjUwMCIsImFjciI6ImF1dGhfbGRhcF9zZXJ2ZXIiLCJjX2hhc2giOiJNRHp0eFFoRk9obFFXelVDdl9XVzdnIiwic19oYXNoIjoid1VGS0NFWV8xNWo4RFZKUUFsbTVrQSIsImF1dGhfdGltZSI6MTYxNDI2NjQ1MywiZXhwIjoxNjE0MjcwMDU0LCJncmFudCI6ImF1dGhvcml6YXRpb25fY29kZSIsImlhdCI6MTYxNDI2NjQ1NH0.aaeq4ZrOpWcMmcv69CgYaWNpR-DcLtkKUespStWZY_Y&session_id=469f56b5-13fd-45f1-b03f-9132a733aac1&state=b3b84a89-93bf-43b1-b97d-97f967d9171d&session_state=f6eb5c6f93a4e6dfdf961251e207fcd941fa4695fea9cae18fce288231b7caf6.ec2fea2e-c35a-4812-8fbe-d6f454281158&sid=87028410-a165-4c61-908c-86f7e3fecc3b

-------------------------------------------------------
REQUEST:
-------------------------------------------------------
POST /oxauth/restv1/token HTTP/1.1
Content-Type: application/x-www-form-urlencoded
Host: dluu
Authorization: Basic MDAwOC01MjVhOTVhMy01ZmUxLTRlY2YtODc4Yy0wNmY0MzhlM2Y1MDA6VjlSS1VaT3Rmazky

grant_type=authorization_code&code=b52fa9ea-cfe2-45b7-b88a-040e6b969111&redirect_uri=https%3A%2F%2Fdluu%2Foxauth-rp%2Fhome.htm

-------------------------------------------------------
RESPONSE:
-------------------------------------------------------
HTTP/1.1 200
Cache-Control: no-store
Connection: Keep-Alive
Content-Length: 1794
Content-Type: application/json
Date: Thu, 25 Feb 2021 15:20:54 GMT
Keep-Alive: timeout=5, max=100
Pragma: no-cache
Server: Apache/2.4.29 (Ubuntu)
Strict-Transport-Security: max-age=31536000; includeSubDomains
X-Content-Type-Options: nosniff
X-Xss-Protection: 1; mode=block

{"access_token":"eyJraWQiOiI0MDM5ZjZkYi1hZTM4LTQ5MzQtOGI1ZC1jYTkzNzdmODljNWRfc2lnX3JzMjU2IiwidHlwIjoiSldUIiwiYWxnIjoiUlMyNTYifQ.eyJhdWQiOiIwMDA4LTUyNWE5NWEzLTVmZTEtNGVjZi04NzhjLTA2ZjQzOGUzZjUwMCIsInN1YiI6IkIxRjMtQUVBRS1CNzk4IiwieDV0I1MyNTYiOiIiLCJjb2RlIjoiZDFkNmZjY2ItZWUyMS00NmI3LTg0Y2YtMTQ4M2ViZDFkODU3Iiwic2NvcGUiOlsib3BlbmlkIiwidXNlcl9uYW1lIiwiZW1haWwiXSwiaXNzIjoiaHR0cHM6Ly9jZS1kZXY1LmdsdXUub3JnIiwiY2xhaW0xIjoidmFsdWUxIiwidG9rZW5fdHlwZSI6ImJlYXJlciIsImV4cCI6MTYxNDI2Njc1NCwiaWF0IjoxNjE0MjY2NDU0LCJjbGllbnRfaWQiOiIwMDA4LTUyNWE5NWEzLTVmZTEtNGVjZi04NzhjLTA2ZjQzOGUzZjUwMCIsInVzZXJuYW1lIjoib3hBdXRoIFRlc3QgVXNlciJ9.Rm5kc6g1CXt9EL9J-we83iy9_MsNiJjVtWW_0IfkT5UGCGTx7Td6f2pyvurcFTNNyrANP6yI6oYIBK_yqldfQ-zG3YxVBMidPCQo8dcYU9nJlZaq11R6glYEDOrnMrLTu9YM2CciyhtMEfHyhL0p2XYgkpdjbaa3GWt-dmh5bqqAJ2pP-59e2MDCcskrBOFUaIaCy7g2odYn9HUPcKKJB-PVVHUn-oNssE6kVLkT0B9fb75tutf9tT5JHiX4VRdAarfIVPl1JEnjws16UY4mClaQ7NuDM92PqyxVuVaE1EZgXeX26VqAkiawNB0lmwd4oHhCDV7YHoyhFr3H1eCPAg","refresh_token":"5a80dffa-f96b-4b62-8f5b-c933b10cf513","id_token":"eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJhdF9oYXNoIjoicmJkdE9sdHEyOHIyNlZCZTFXMjhSQSIsInN1YiI6IkIxRjMtQUVBRS1CNzk4IiwiY29kZSI6IjI2OGVlZjY1LTUyNDMtNDQ1Mi05Zjg2LWMyMDhlMjVmNWY3ZCIsImFtciI6WyItMSJdLCJpc3MiOiJodHRwczovL2NlLWRldjUuZ2x1dS5vcmciLCJub25jZSI6IjRjN2UwNjNmLWE3YjMtNDg2NS04MTgzLWRhMWQ3Mzk5YTQyZCIsInNpZCI6Ijg3MDI4NDEwLWExNjUtNGM2MS05MDhjLTg2ZjdlM2ZlY2MzYiIsIm94T3BlbklEQ29ubmVjdFZlcnNpb24iOiJvcGVuaWRjb25uZWN0LTEuMCIsImF1ZCI6IjAwMDgtNTI1YTk1YTMtNWZlMS00ZWNmLTg3OGMtMDZmNDM4ZTNmNTAwIiwiYWNyIjoiYXV0aF9sZGFwX3NlcnZlciIsImNfaGFzaCI6Ik1EenR4UWhGT2hsUVd6VUN2X1dXN2ciLCJhdXRoX3RpbWUiOjE2MTQyNjY0NTMsImV4cCI6MTYxNDI3MDA1NSwiZ3JhbnQiOiJhdXRob3JpemF0aW9uX2NvZGUiLCJpYXQiOjE2MTQyNjY0NTV9.AACxuBXsPgssVVlbzVD-XJCq3KZTdC4wRpUotV5Qsr4","token_type":"bearer","expires_in":299}

-------------------------------------------------------
REQUEST:
-------------------------------------------------------
POST /oxauth/restv1/token HTTP/1.1
Content-Type: application/x-www-form-urlencoded
Host: dluu
Authorization: Basic MDAwOC01MjVhOTVhMy01ZmUxLTRlY2YtODc4Yy0wNmY0MzhlM2Y1MDA6VjlSS1VaT3Rmazky

grant_type=refresh_token&scope=openid+user_name+email&refreshToken=5a80dffa-f96b-4b62-8f5b-c933b10cf513

-------------------------------------------------------
RESPONSE:
-------------------------------------------------------
HTTP/1.1 200
Cache-Control: no-store
Connection: Keep-Alive
Content-Length: 1228
Content-Type: application/json
Date: Thu, 25 Feb 2021 15:20:55 GMT
Keep-Alive: timeout=5, max=100
Pragma: no-cache
Server: Apache/2.4.29 (Ubuntu)
Strict-Transport-Security: max-age=31536000; includeSubDomains
X-Content-Type-Options: nosniff
X-Xss-Protection: 1; mode=block

{"access_token":"eyJraWQiOiI0MDM5ZjZkYi1hZTM4LTQ5MzQtOGI1ZC1jYTkzNzdmODljNWRfc2lnX3JzMjU2IiwidHlwIjoiSldUIiwiYWxnIjoiUlMyNTYifQ.eyJzdWIiOiJCMUYzLUFFQUUtQjc5OCIsImNvZGUiOiJkODc2OTg3My1hMTIzLTQxOWUtYWE5ZS1kNDU4NzgyYTE2MzkiLCJpc3MiOiJodHRwczovL2NlLWRldjUuZ2x1dS5vcmciLCJ0b2tlbl90eXBlIjoiYmVhcmVyIiwiY2xpZW50X2lkIjoiMDAwOC01MjVhOTVhMy01ZmUxLTRlY2YtODc4Yy0wNmY0MzhlM2Y1MDAiLCJhdWQiOiIwMDA4LTUyNWE5NWEzLTVmZTEtNGVjZi04NzhjLTA2ZjQzOGUzZjUwMCIsIng1dCNTMjU2IjoiIiwicmVmcmVzaF90b2tlbiI6IjVhODBkZmZhLWY5NmItNGI2Mi04ZjViLWM5MzNiMTBjZjUxMyIsInNjb3BlIjpbIm9wZW5pZCIsInVzZXJfbmFtZSIsImVtYWlsIl0sImdyYW50X2lkIjoiOTc2NTBmYWMtYWE0NS00MDY4LWEzNWItYmY1YWVlMjYxZDU3IiwiY2xhaW0xIjoidmFsdWUxIiwiZXhwIjoxNjE0MjY2NzU1LCJpYXQiOjE2MTQyNjY0NTUsInVzZXJuYW1lIjoib3hBdXRoIFRlc3QgVXNlciJ9.uIuzMiPm_PL2rtHH3mwq74EG975928DCUUL2w6WtT_zbgweMYdZSCdxEBuRC5S0tFIX4w9T93AtRasjzZd0a0qxHQY9Qm3_zey6rUoa4NntPNapAwY9qHETvNEkIj8fplt-nttojogZ5l2nqiPXCY1CKt9zLx7_QoCaBfWGZuigD0agI80wQzZ9yJOtVCGgRwr7WdFwB1PasXn_yjhYqpkN3WffY-hv3QtLYKWzXUFGxVQKbjeANei0CjdTBD5MNHcvydJo6ca3g5fo7TwsOlUYlldOLAJzoR3Yh8CupAtLc0SuXvJqXqjdxHVwLI-AqNyjq2eMxLU97sI68Nb46yA","refresh_token":"7ac697ec-6764-4624-b34f-9b33abe3e865","scope":"openid user_name email","token_type":"bearer","expires_in":299}

AT2: eyJraWQiOiI0MDM5ZjZkYi1hZTM4LTQ5MzQtOGI1ZC1jYTkzNzdmODljNWRfc2lnX3JzMjU2IiwidHlwIjoiSldUIiwiYWxnIjoiUlMyNTYifQ.eyJzdWIiOiJCMUYzLUFFQUUtQjc5OCIsImNvZGUiOiJkODc2OTg3My1hMTIzLTQxOWUtYWE5ZS1kNDU4NzgyYTE2MzkiLCJpc3MiOiJodHRwczovL2NlLWRldjUuZ2x1dS5vcmciLCJ0b2tlbl90eXBlIjoiYmVhcmVyIiwiY2xpZW50X2lkIjoiMDAwOC01MjVhOTVhMy01ZmUxLTRlY2YtODc4Yy0wNmY0MzhlM2Y1MDAiLCJhdWQiOiIwMDA4LTUyNWE5NWEzLTVmZTEtNGVjZi04NzhjLTA2ZjQzOGUzZjUwMCIsIng1dCNTMjU2IjoiIiwicmVmcmVzaF90b2tlbiI6IjVhODBkZmZhLWY5NmItNGI2Mi04ZjViLWM5MzNiMTBjZjUxMyIsInNjb3BlIjpbIm9wZW5pZCIsInVzZXJfbmFtZSIsImVtYWlsIl0sImdyYW50X2lkIjoiOTc2NTBmYWMtYWE0NS00MDY4LWEzNWItYmY1YWVlMjYxZDU3IiwiY2xhaW0xIjoidmFsdWUxIiwiZXhwIjoxNjE0MjY2NzU1LCJpYXQiOjE2MTQyNjY0NTUsInVzZXJuYW1lIjoib3hBdXRoIFRlc3QgVXNlciJ9.uIuzMiPm_PL2rtHH3mwq74EG975928DCUUL2w6WtT_zbgweMYdZSCdxEBuRC5S0tFIX4w9T93AtRasjzZd0a0qxHQY9Qm3_zey6rUoa4NntPNapAwY9qHETvNEkIj8fplt-nttojogZ5l2nqiPXCY1CKt9zLx7_QoCaBfWGZuigD0agI80wQzZ9yJOtVCGgRwr7WdFwB1PasXn_yjhYqpkN3WffY-hv3QtLYKWzXUFGxVQKbjeANei0CjdTBD5MNHcvydJo6ca3g5fo7TwsOlUYlldOLAJzoR3Yh8CupAtLc0SuXvJqXqjdxHVwLI-AqNyjq2eMxLU97sI68Nb46yA
AT2 claims: {"sub":"B1F3-AEAE-B798","code":"d8769873-a123-419e-aa9e-d458782a1639","iss":"https://dluu.org","token_type":"bearer","client_id":"0008-525a95a3-5fe1-4ecf-878c-06f438e3f500","aud":"0008-525a95a3-5fe1-4ecf-878c-06f438e3f500","x5t#S256":"","refresh_token":"5a80dffa-f96b-4b62-8f5b-c933b10cf513","scope":["openid","user_name","email"],"grant_id":"97650fac-aa45-4068-a35b-bf5aee261d57","claim1":"value1","exp":1614266755,"iat":1614266455,"username":"oxAuth Test User"}

```