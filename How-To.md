## Precondition

You need accounts with linked public keys. Therefore an account must have at least one outgoing transaction.

You can interact with the IdentityVerification contract in the following three ways:
- [using Ardors official web interface only](#1-using-ardors-official-web-interface-only)
- [using the IdentityVerificationClient tool for message and token creation](#2-using-the-identityverificationclient-tool-for-message-and-token-creation)
- [using the IdentityVerificationClient tool for the whole verification process](#3-using-the-identityverificationclient-tool-for-the-whole-verification-process)

## 1. Using Ardors official web interface only

If you don't want to rely on third party tools (our IdentityVerificationClient in this case), you can go through the verification process by only using Ardors official web interface. If you don't run an own node, use Jeluridas official [testnet](https://testardor.jelurida.com/index.html) node or the one from [some.one](https://testardor.some.one/index.html). The contract was made with Ardor version 2.2.1. The web interface changed from version 2.2.1 to version 2.2.2. If you're using version 2.2.2 please ignore the Contract Reference field and continue including the messages as shown below. The following steps need to be done manually.

### 1. (optional) gathering contract informations:
To gather contract informations, paste the following message string into the attached message field of a payment transaction:

`{"contract":"IdentityVerification","params":{"type":"infoRequest"}}`
  
Set the recipient to the contract runner account and send a payment transaction with at least the fee amount for the infoResponse message (see [technical description](https://github.com/somedotone/IdentityVerification/wiki/Technical-Description) why).
You will get a payment transaction returned including the overpaid amount (if there is one) and a public message containing the infoResponse message. (See [technical description](https://github.com/somedotone/IdentityVerification/wiki/Technical-Description) for parameter description)

<img src="./assets/infoRequest_manually.png" width="600">

*send info request*

![](./assets/returnedPayment.png)
*received info response*

<img src="./assets/infoResponse_manually.png" width="500">

*info response*

### 2. obtaining challenge text:
To obtain the challenge text, send a payment transaction with again at least the fee amount for the returning challengeTextResponse transaction. This time include the following message:
 
`{"contract":"IdentityVerification","params":{"accountRS":"<accountRS involved in verification>","resources":"<resource type>","type":"challengeTextRequest"}}`

Replace `<accountRS involved in verification>`  with the account address of the ardor account used for verification. Also specify the online resource you want to post the token on by replacing the `<resource type>`. (See [technical description](https://github.com/somedotone/IdentityVerification/wiki/Technical-Description) for available online resources)
In response you will get a payment transaction \(including the overpaid price\) with the following encrypted response message:

`{"signature":"<signature of challenge text>","challengeText":"<challenge text>","type":"challengeTextResponse"}`

(See [technical description](https://github.com/somedotone/IdentityVerification/wiki/Technical-Description) for parameter description )  
Store the message somewhere temporary.

<img src="./assets/challengeTextRequest_manually.png" width="600">

*send challenge text request*

<img src="./assets/challengeTextResponse_manually.png" width="500">

*encrypted challenge text response*

### 3. creating token:
Use the challengeText value inside the previous stored challengeTextResponse message as token generation data and generate the token with the account specified in the challengeText. You can find the token generation interface via Settings -> Generate Token. After generation, wrap the token with the following token tag `** Ardor Identity Verification Token **`. A valid token could look like this:  

\*\* Ardor Identity Verification Token \*\* a0fkjvcaofrhlboq0lsnpfvnpv8mudogm1353fl3vseug3ihtkv924kmugv7g1g1bel21tt6qkgan3hdcbl9qam8c542euca3dl1v06a8vn0d0fsjalr91vou8vhlc6pgf881r4vprn3uvsg8mpu5rharhpth643  
\*\* Ardor Identity Verification Token \*\*

<img src="./assets/tokenGeneration_manually.png" width="600">

*token generation*

### 4. posting the token:
post the token publicly with the online resource type you have specified. 
Store the url temporary.

<img src="./assets/tokenPasted_manually.png" width="600">

*pastebin token post*

### 5. requesting verification:
Send a payment transaction with at least the verification price to the contract runner account (50 by default). This transaction has to be send by the account specified in the challgengeTextRequest message. Include the following accountVerificationRequest message:

`{"contract":"IdentityVerification","params":{"signature":"<signature value from challengeTextResponse message>","challengeText":"<challenge text value from challengeTextResponse message>","type":"accountVerificationRequest","url":"<url of token>"}}`
 
Replace `<signature value from challengeTextResponse message>`  with the signature and `<challenge text value from challengeTextResponse message>` with the challengeText value of the temporary stored challengeTextResponse message. Also replace `<url of token>`  with the temporary stored url.

**Caution:** The accountVerificationRequest message shown in the *send account verification request* image was send encrypted. This gives a user the ability to annonymously verify the account. This is of course not as meaningful as an unencrypted verification request where everybody can see the url, but there might be some use case for annonymous account verification.

After successfully claiming the token, the contract runner attaches an account property with the name `idVerConChallengeText` appended by an index and the challenge text as value. If you've paid more then the price, you'll get a payment transaction including the overpaid price returned.

<img src="./assets/accountVerificationRequest_manually.png" width="600">

*send account verification request*

![](./assets/accountPropertyTransaction_manually.png)
*receive account property*

![](./assets/accountProperty_manually.png)
*account property*


## 2. Using the IdentityVerificationClient tool for message and token creation

This section uses the [client tool](https://github.com/somedotone/IdentityVerificationClient/releases/tag/v0.1.0) as it was submitted to Jelurida for the hackathon. All steps can be done with the advanced version, too.

### 1. (optional) gathering contract informations:
This message is generated by default. Just copy the message text from the Info Request Message Field and continue with step 1 in section 1.

<img src="./assets/infoRequest_creating.png" width="500">

*info request message*

### 2. obtaining challenge text:
To obtain the challenge text, input the account address of the account you are using for the verification process and select the online resource. After this,  generate the message by clicking on the generate Message button. Continue with step 2 in section 1 and copy and paste the ChallengeTextResponse message into the Challenge Text Response Message field (Token Generation tab).

<img src="./assets/challengeTextRequest_creating.png" width="500">

*challenge text creation*


### 3. creating token:
To create the token, input the passphrase of the account specified in the challengeText and click on the generate Token button. The passphrase is never going to leave the tool in any way (validate the code to proof this statement).

<img src="./assets/tokenCreation_creating.png" width="500">

*token creation*

### 4. posting the token:
post the token publicly with the online resource type you have specified. 

### 5. requesting verification:
Input the url in the Token Location Url field and generate the accountVerificationRequest message by clicking on the generate message button. Continue with step 5 of section 1.

<img src="./assets/accountVerificationMessage_creating.png" width="500">

*account verification request creation*


## 3. Using the IdentityVerificationClient tool for the whole verification process

This section can only be done with the advanced [client tool](https://github.com/somedotone/IdentityVerificationClient/releases/tag/v0.9.3) version.

### 1. (optional) gathering contract informations:
This message is generated by default. Just input the passphrase of the message handling account and click the send Message button. The passphrase is never going to leave the tool in any way (validate the code to proof this statement).  
After waiting for the response (which can take up to 3 minutes), the text fields inside the Info tab should be filled with the infoResponse values.

<img src="./assets/infoRequest_tool.png" width="500">

*info request*

### 2. obtaining challenge text:
To obtain the challenge text, input the account address of the account you're using for the verification process and select the online resource in the Challenge Text tab. Generate the message by clicking on the generate Message button and send it via the send Message button.

<img src="./assets/challengeTextRequest_tool.png" width="500">

*challenge text request*

### 3. creating token:
After the tool received the challgengeTextResponse message successfully, it automatically switch to the Token Generation tab and shows the responded message. The only thing to do is to set the passphrase specified in the challenge text as passphrase of the sending account (if not already set) and hit the generate Token button.

<img src="./assets/tokenCreation_tool.png" width="500">

*token generation*

### 4. posting the token:
copy the token with the copy button and post it publicly on the online resource you have specified.

### 5. requesting verification:
Input the url in the Token Location Url field and generate the generate the accountVerificationRequest message by clicking on the generate message button. Set the amount to at least the contract price amount (50 by default) and send the message with the account specified in the challenge text by clicking on the Send Message button. If the verification process proceed successfully, the property name, the property value and the transaction fullHash of the account property transaction is shown inside the info field. In case of an error, the error message returned from the contract will be shown inside the info field.

<img src="./assets/accountVerificationRequest_tool.png" width="500">

*account verification*

<img src="./assets/underpaidError_tool.png" width="500">

*underpaid error*
