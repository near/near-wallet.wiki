### Testing Releases
The latest release will most often be available on https://wallet.testnet.near.org


### Scenarios to Test

**Creating and setting up an account**
1. Create an account
  a. Choose seed phrase recovery
2. Enable email recovery
3. Enable phone recovery

**Recovering an account**
In a new browser (or in incognito/private browsing)
1. Recover account using seed phrase
2. Recover account using email recovery
3. Recover account using phone recovery

**Enabling 2FA**
On the `/profile` page
1. Enable 2FA with phone verification

**Recovering an account with 2FA enabled**
In a new browser (or in incognito/private browsing)
1. Recover account using seed phrase
  a. You should not receive a verification code
2. Recover account using email recovery
  a. You should receive a verification code
3. Recover account using phone recovery
  a. You should receive a verification code
 

### Reporting Issues
Please report any unexpected behavior or errors. 

Do do so, open a new issue, and select the "Bug" template.

Fill in the template, and add screenshots of any errors that appear in the browser developer console.
