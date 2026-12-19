# Phishing-Email-Investigation

## Why I built it:

I wanted to understand how a SOC analyst would investigate a suspicious email reported by an employee and determine whether it was malicious.

## Objective:

Analyse a simulated phishing email, identify indicators of compromise and document the investigation.


## What I used:

- Email body analysis
- Sender analysis
- Email header analysis
- VirusTotal
- Dynamic malware analysis using Sandboxing tool Any.run
- URL/domain analysis using urlvoid

## What I did:

- Analysed the email headers
- Checked the sender and sending infrastructure
- Extracted URLs and other indicators
- Analysed Suspicious links
- Checked indicators against threat intelligence sources
- Documented the evidence
- Reached a final verdict on whether the email was malicious 

## What I learned:

- How to analyse Suspicious emails
- How to identify and extract IOCs
- How to use threat intelligence during an investigation.
- How to document security findings clearly

## Outcome:

Created a structured phishing investigation report containing the evidence, analysis and final verdict.

## Evidence:

- Investigation report
- Screenshots of the analysis
- Sample email headers
- IOC list

IMPORANT NOTE: Please refer to the "Steps" section, which is followed after this, to see the Investigation report, screenshots of the analysis, sample email headers, IOC list

## Steps:

### 1.	Email Body Analysis:

a.) Is the email poorly written – Yes

b.) Does the email create the sense of urgency – No

c.) Does the email directs you to click on the link or download the attachment – Yes 
d.) Purpose to click the link – Account payable sent you a document to review and sign.
e.) Logo – Docusign.

<img width="940" height="480" alt="image" src="https://github.com/user-attachments/assets/e74da08f-8df8-4bb9-a729-146f77be36c6" />

### 2.	Sender Analysis:

  a.)	Reputation the sender domain.

  <img width="940" height="508" alt="image" src="https://github.com/user-attachments/assets/b03544f7-a64f-4f7c-bf16-26807d2d58dc" />

  b.)	Is the Domain Lookalike/ Misspelled – No

  c.)	IP reputation of the sender domain via WHOislookup

  <img width="940" height="501" alt="image" src="https://github.com/user-attachments/assets/c3253a59-7f68-4c79-b575-5bd5707d6598" />

  <img width="940" height="570" alt="image" src="https://github.com/user-attachments/assets/e748da76-6014-4a42-83d5-181dc41f9d1d" />

  d.)	IP reputation of the sender via Virus total and WHOislookup

  <img width="940" height="536" alt="image" src="https://github.com/user-attachments/assets/3b1e0fbc-5a0c-4f0e-ba65-0f819a45ae1c" />

  <img width="940" height="522" alt="image" src="https://github.com/user-attachments/assets/639b03f3-6da1-43f4-bab8-05ea91c0c6a6" />

  <img width="940" height="574" alt="image" src="https://github.com/user-attachments/assets/48e894e4-83f8-4d09-b456-b26f54926ca4" />

### 3.	Header analysis: Via MXTOOLBOX 
 
    According to Header analysis: SPF = Pass, DKIM = Pass, DMARC = Pass.
      
       b.)SCL, BCL scores
    
        SCL: 9, BCL: 0
        
    SCL 9 means the message was evaluated as High confidence spam (sent to Junk or Quarantined), and BCL 0 means Microsoft does not consider it bulk mail.

       c.)From and return to path are same?
    
          al.bird@consilio.com  – yes both are same

### 4.) URL/Attachments are submitted to dynamic malware analysis (Any.run):

  <img width="940" height="504" alt="image" src="https://github.com/user-attachments/assets/c4ab3c7c-0597-40a1-9937-d3e39bf6fb82" />

  <img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/0dc597af-0420-41cf-9a17-f837bcf48c68" />

  <img width="940" height="544" alt="image" src="https://github.com/user-attachments/assets/9e2f8f2b-a770-49d9-8f11-55d914c0a824" />

  <img width="940" height="531" alt="image" src="https://github.com/user-attachments/assets/99e866a2-c349-4bad-ab27-24fd10379a0c" />

  <img width="940" height="563" alt="image" src="https://github.com/user-attachments/assets/28953e59-8d2b-4b5a-9382-633cbe375096" />

  <img width="940" height="601" alt="image" src="https://github.com/user-attachments/assets/2adefdcb-5473-4b3c-b32a-76d6c2e1ccf5" />

  <img width="658" height="572" alt="image" src="https://github.com/user-attachments/assets/5018f6a3-0eea-4b0e-b711-5b864c1c33a5" />


- The email contains a 2 links - hxxps[://]tqens2w3njec25s57q3ozsnfjmec7fxs64oqahs6dfn64zux2moq[.]arweave[.]net/nAjZattqSC12Xfw27MmlSwgvlvL3HQAeXhlb7maX0x0#al[.]bird@consilio[.]com

hxxps[://]u28165663[.]ct[.]sendgrid[.]net/ls/click?upn=QuX5-2Fce9xvtMoZhOnYFgoMN93jXQk42XXDiQFBMk-2B6c-3DAbxN_tCwldxde7XHLLHpdaNkE-2BGqOpTp96dxbAPlSIJvoPXH9MJ4z6eBajC0Y8W3q7CX9BGzfMs68UV03-2FTOcjVysL1gSDZ3DU5N8U5Vr-2BOH6S9yYkyqJ5qEVXQngTxtG-2Ft2aQVEnebAMDZky87tychBT1HzBcz8kD6rh1xoAnsPsZVvOOJIbT4RLf1px1IDjC8449XhThJtjgXeZty3-2FpXjqtQ-3D-3D

- They have been marked as Malicious on VT and URLvoid.

We need to perform the following remediation actions.

### Remediation actions:


1.	Check how many of them have received this email-from email Gateway. More the numbers-higher the priority.
  
2.	Soft delete the emails using Microsoft Defender of endpoint. (MDO) for all the users.

3.	Block the Sender domain, IP, URL on Microsoft Defender of endpoint.

4.	Block the sender email address, and the Domain on the email gateway example: Mimecast

5.	In case of Credential Harvesting attack – raise an incident to the IT helpdesk or the IAM team to change the password for all those users who accessed the link.


### Observations, Analysis and Conclusion of the incident:

From email address: al.bird@consilio.com>
To email address: d0f415b0-ed93-425a-a667-899758cdcb3f@eu.phisher.knowbe4.com 
 Subject: [Phish Alert] Action Required: Signature Required For Payments
Domain: consilio.com
Created on: 1996-12-27
Header analysis: Email originated from the IP (18.184.203.244), clean on VT and, This IP was reported 2 times. Confidence of Abuse is 0%, The SPF, DKIM and DMARC as follows

According to Header analysis: SPF = Pass, DKIM = Pass, DMARC = Pass.
SCL : 9 and BCL: 0
URL Behaviour & attachment: There is 2 URLS and no attachments.

hxxps[://]ipfs[.]io/ipfs/QmXPNdAkc4dLEpQN9dBDV3H5dDDSK5jqhHmMbrDWBhUHTU?filename=usiisieowoow[.]html#kmortensen@
Sandbox and content analysis:

Email content: 

The email contains a 2 links - hxxps[://]tqens2w3njec25s57q3ozsnfjmec7fxs64oqahs6dfn64zux2moq[.]arweave[.]net/nAjZattqSC12Xfw27MmlSwgvlvL3HQAeXhlb7maX0x0#al[.]bird@consilio[.]com

hxxps[://]u28165663[.]ct[.]sendgrid[.]net/ls/click?upn=QuX5-2Fce9xvtMoZhOnYFgoMN93jXQk42XXDiQFBMk-2B6c-3DAbxN_tCwldxde7XHLLHpdaNkE-2BGqOpTp96dxbAPlSIJvoPXH9MJ4z6eBajC0Y8W3q7CX9BGzfMs68UV03-2FTOcjVysL1gSDZ3DU5N8U5Vr-2BOH6S9yYkyqJ5qEVXQngTxtG-2Ft2aQVEnebAMDZky87tychBT1HzBcz8kD6rh1xoAnsPsZVvOOJIbT4RLf1px1IDjC8449XhThJtjgXeZty3-2FpXjqtQ-3D-3D

They have been marked as Malicious on VT and URLvoid.

Conclusion: This is a Phishing email.

### Action Taken: 

1.	Block the Sender domain, IP, URL on Microsoft Defender of endpoint.
2.	Soft deleted the emails using Microsoft Defender of endpoint. (MDO) for all the users.
3.	Block the sender email address, and the Domain on the email gateway example: Mimecast
4.	In case of Credential Harvesting attack – raise an incident to the IT helpdesk or the IAM team to change the password for all those users who accessed the link.

### Next step:

	Closing the incident as True positive.




