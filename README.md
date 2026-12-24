# Investigation Report 

## Findings 

| Field       | Details                                                      |
|-------------------|--------------------------------------------------------------------|
| Time  | 26 January 2021 06:41:18 UTC                                                         |
| IOC Domain         | pashter.com   |
| IOC IP      | 93.99.104.210                                                      |
| Filename           | puzzleToCoCanDa.PDF (disguised ZIP archive)                                             |
| Attachment Type        | ZIP archive disguised as PDF                                             |
| Sender           | bill.jobs@microapple.com                                               |
| Recipient  | themajoronearth@gmail.com                                                        |
| Reply-To         | negeja3921@pashter.com   |
| Email Subject      |   A Hope to CoCanDa                                                    |
| Email Authentication           | SPF Failed                                             |
| Email Service        | emkei.cz                                             |
| Extracted Files          | Daughterscrown (JPEG), GoodJobMajor (PDF), money.xlsx (Excel)                                                |
| Host           | Not identified                                             |
| Possible Malware Family        | Not identified                                             |
| SHA256 Hash          | Not calculated                                                |

## Investigation Summary

The investigation identified a suspicious email sent from bill.jobs@microapple.com to themajoronearth@gmail.com with the subject "A Hope to CoCanDa".   

Analysis of the email headers revealed that SPF authentication failed, indicating that the sending mail server's IP address was not authorised to send emails on behalf of microapple.com.  

The email also contained a discrepancy between the From address and the Reply-To address, which is a common indicator of phishing or spoofing activity.  

The Reply-To address was identified as negeja3921@pashter.com. Further investigation determined that the email service Emkei.cz was used, which is described as a web-based tool capable of creating and sending fake emails.  

The email contained an attachment presented as a PDF file. However, analysis of its file signature revealed that the attachment was actually a ZIP archive. After extraction, the archive contained three files:  

1) A JPEG image file (identified from its file signature).  
2) A PDF document.  
3) An Excel workbook.  

Additional analysis of the Excel workbook revealed Base64-encoded data. 

Metadata examination using ExifTool identified the actor's name as Pestero Negeja. The investigation also identified the location associated with the attacker as "The Martian Colony, Beside Interplanetary Spaceport."  

The domain pashter.com was identified in the Reply-To address and is considered a suspicious domain.

## Who, What, When, Where, Why, How 

### Who - Who was involved? 

Sender: bill.jobs@microapple.com (spoofed/suspicious sender address) 

Recipient: themajoronearth@gmail.com 

Reply-To Address: negeja3921@pashter.com 

Identified Threat Actor: Pestero Negeja 

<img width="2175" height="808" alt="image" src="https://github.com/user-attachments/assets/8f9b130d-aa57-49d9-83a4-4484aee91b66" />


### What - What happened? 

A malicious email was delivered to the recipient containing a fraudulent attachment. The email exhibited signs of spoofing and attempted to direct responses to a different email address. The attachment was disguised as a PDF but was actually a ZIP containing additional files. 

<img width="1992" height="1090" alt="image" src="https://github.com/user-attachments/assets/109a7c3a-f5ed-4166-81a1-c90de64561f8" />


### When - When did this occur and is it still happening? 

The email was sent on 26 January 2021 at 06:41:18 UTC 
The available investigation evidence does not establish whether the activity continued after the reported email.

### Where - Where in the environment did this happen? 

- Email communication channel. 
- The email was delivered to the recipient's mailbox. 
- The malicious attachment was analyzed within a controlled investigation environment. 
- The attacker's reported location was identified as The Martian Colony, Beside Interplanetary Spaceport.

<img width="709" height="328" alt="image" src="https://github.com/user-attachments/assets/c7601143-5db7-4908-a32b-6177d7bbd532" />

### Why - Why did this happen? 

The available evidence suggests the intent was to deliver a threatening or malicious message while hiding the true identity through spoofed email techniques and misleading attachments. 

## How - How did this happen? 

- The actor used the Emkei.cz fake email service. 
- The sender spoofed the email appearance. 
- SPF validation failed, indicating unauthorized use of the sending domain. 
- The Reply-To address differed from the From address. 
- The attachment was presented as a PDF while actually being a ZIP. 
- The ZIP contained multiple files, including a JPEG, PDF and Excel workbook containing encoded information used to reveal further attacker details. 

<img width="1097" height="832" alt="image" src="https://github.com/user-attachments/assets/caaaabcc-933a-441a-a254-1f588b190644" />

## Recommendations 

1) Block or monitor communications associated with pashter.com. 

2) Investigate emails containing similar subjects, sender addresses, message IDs or domains. 

3) Review and enforce SPF, DKIM and DMARC policies. 

4) Flag emails with mismatched From and Reply-To addresses. 

5) Verify attachment file signatures. 

6) Conduct all suspicious attachment analysis within isolated virtual machines or sandbox environments. 

7) Search the environment for additional emails originating from the same sender or Reply-To address. 

8) Educate users on recognizing spoofed emails and suspicious attachments. 
