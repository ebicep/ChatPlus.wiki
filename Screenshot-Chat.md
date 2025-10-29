# OUTDATED : IMGUR NO LONGER PROVIDES API SUPPORT

***

***

***

***

# Auto Upload Settings

1. Go to https://api.imgur.com/oauth2/addclient and create a new client

![image](https://github.com/user-attachments/assets/1c474051-3c7d-488f-bd0c-90cd2336d88b)

2. Go to https://imgur.com/account/settings/apps

3. You should then see

![image](https://github.com/user-attachments/assets/85b057bd-04d3-435e-84ca-7ba326b1e0cf)

4. If you are using `Anonymous Upload` (Uploaded images **ARE NOT SAVED** to your account) then use Client ID as `Secret`

5. If you are **NOT** using `Anonymous Upload` (Uploaded images **ARE SAVED** to your account) then go to https://api.imgur.com/oauth2/authorize?client_id=YOUR_CLIENT_ID&response_type=token (Replace YOUR_CLIENT_ID with your Client ID)

6. Sign in + Allow then use access_token value as `Secret`

![image](https://github.com/user-attachments/assets/3c0812d4-bba1-41fe-9b36-96f7f35e88d5)
