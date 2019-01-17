# Technical Description

The following diagram is a detailed extension to the sequence diagram shown inside the README of this repository. It shows the whole identity verification process in depth.

![](https://github.com/somedotone/IdentityVerification/blob/master/assets/sequence-diagram-detailed.svg)

The Identity Verification process consists of two mandatory \(Challenge Text, Verification\) and one optional \(Contract Information\) step.

## Contract Information

### infoRequest

A user is able to get all relevant informations for the verification process by sending an information request message to the contract. The request message has to be embedded into a payment transaction and has to be loaded with at least the fee amount. This amount will then be used by the IdentityVerification contract to response to the request message. In case it is funded with more than the fee amount, the returning amount will be the send amount minus the transaction fees so that a user does not lose any money unintentionally.

The reason for this design in contrast to just send a message transaction and let the contract pay the response fee is to prevent a "DDOS" like attack where the contract could be running out of money. The same mechanism is used for the challenge text request message. In general all overpaid funds are going to be returned to the user in any cases \(Except if a user sends an attached message that does not trigger the contract\).

The info request message includes the following params field:

| Field | Value |
| :--- | :--- |
| type | infoRequest |

This field is included in every payment transaction that interacts with the contract. It indicates the message type \(the whole messaging is based on a custom protocol which is embedded into the params respectively message object to make it independent from the communication channel\).

### infoResponse

In response, the contract sends a payment transaction to the user with the following unencrypted message fields \(this is the only unencrypted message created by the contract\):

| Field | Value / Description |
| :--- | :--- |
| type | infoResponse |
| chain | supported payment chain \(IGNIS by default\) |
| price | price for verification in hole units \(e.g. 1 = 1 IGNIS\) \(50 by default\) |
| expirationMinutes | minutes after the challenge text expires \(60 by default\) |
| version | hard coded contract version \(v0.9.0\) |
| contractDomain | word which specifies a contract domain / realm \(IdentityVerification by default\) |
| resources | array of supported resources. Supported in this version: facebook, twitter, github, http, https |

## Challenge Text

### challengeTextRequest

To request the challenge text, a user sends the following fields inside the params object:

| Field | Value / Description |
| :--- | :--- |
| type | challengeTextRequest |
| resource | online resource one wants to post the token on. if facebook, github or twitter is selected, the contract checks if the announced url starts with the url of the online resource. E.g. if facebook is selected, the contract checks if the url starts with "[https://facebook.com/](https://facebook.com/)" or "[https://www.facebook.com/](https://www.facebook.com/)". If http or https is specified, it checks only if the url starts with "http://" or "https://" respectively |
| accountRs | ardor account signing the token. In opposite to the verification request transaction, the challenge text request transaction doesn't need to be send by the account signing the token |

### challengeTextResponse

After receiving the challengeTextRequest message, the contract creates the challenge text and responses it to the user via the following message.

| Field | Value / Description |
| :--- | :--- |
| type | challengeTextResponse |
| challengeText | challenge text consisting of: &lt;contractDomain&gt;:&lt;contract version&gt;:&lt;accountRS to verify&gt;:&lt;resource&gt;:&lt;unix timestamp&gt; |
| signature | signature of the challenge text, signed by the contract |

## Verification

After receiving the challenge text, the user needs to create the verification token and surround it with the \*\* Ardor Identity Verification Token \*\*  tag. A valid token could be looking like:

\*\* Ardor Identity Verification Token \*\*
gjfse6j3j7v4u70rcndbl55sfeerr215pgjt5rjm9uq30acdtk3m4ljthfpbsp81ptd4napevhi1kp105ar6qlndp60lvu5jkmeeaqqka6h0en908o9a3mf9mbuvh4muhpf9d9arqtinmd2d54ompgrf5pj9odv8
\*\* Ardor Identity Verification Token \*\*

### accountVerificationRequest

The next step is to post the tagged token on the resource specified in the challenge text and send a payment transaction which covers the price including the following params fields:

| Field | Value / Description |
| :--- | :--- |
| type | accountVerificationRequest |
| challengeText | challenge text from challengeTextResponse message |
| signature | signature from challengeTextResponse message |

### idVerConChallegeText

After receiving the message, the contract checks the payment amount, checks the signature, checks if the contract is inside the time window, checks the version and compares the sender account with the account specified in the challenge text. If everything is ok, it validates the url and tries to request and find the tagged token. If the token could be found, the contract validates the token and finally creates an account property containing the challenge text as value. The property name starts with idVerConChallegeText, where idVerCon stands for identity verification contract, and ends with an index. This index increases whenever a new verification was successfully proceeded. It is therefore possible to link an account with multiple resource. It is also valid, as long as the time didn't expire, to request another verification with the same token at the same location. This leads to two or more properties with the same challenge text, which we think is ok.

