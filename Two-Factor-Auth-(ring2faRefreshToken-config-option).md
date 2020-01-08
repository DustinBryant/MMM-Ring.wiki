Ring allows users to turn on Two-Factor Auth (2fa) for additional security. With 2fa enabled, you are no longer able to authenticate with just your email and password. For automation purposes we need a special refreshToken that can be used long-term with 2fa turned on. A refreshToken does not expire and allows us to bypass email/password/2fa altogether. To get a refreshToken, we're going to use the ring-client-api (https://github.com/dgreif/ring). Perform the following in a terminal window to get your refresh token (this is assuming you have already run ```npm install``` on the MMM-Ring module):

1. Navigate to this folder: **MagicMirror/modules/MMM-Ring/node_modules/ring-client-api**
2. Run the following command and follow all the prompts ```./ring-auth-cli.js```

After entering your information, you will see a refreshToken in the output. Copy the token and open up the MagicMirror config.js file. Remove the ringEmail and ringPwd config options as these will no longer be used. Add ring2faRefreshToken config option instead and set its value to the token from the command above. Restart MagicMirror and Ring should authenticate successfully.

**Example config using 2fa:**
```js
		{
			module: "MMM-Ring",
			position: "middle_center",
			config: {
				ring2faRefreshToken: "TOKEN FROM COMMAND ABOVE"
			}
		},
```
Note: Your refreshToken is just as valuable as an email/password so treat it with the same care you would a password. It can also be used for accounts that do not have 2fa enabled if you don't want your email/password in plain text in a config file.

This information was adapted for use with the MMM-Ring module from the underlining ring-client-api (https://github.com/dgreif/ring) wiki entry for **Two Factor Auth** (see https://github.com/dgreif/ring/wiki/Two-Factor-Auth).