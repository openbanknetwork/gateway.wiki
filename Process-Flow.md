![Flowchart](https://docs.google.com/drawings/d/1eCcND_wXWt2q0uP-MN3tSqve55vYVmesQe70rdMl7w8/pub?w=960&h=720)

> Before using upscale lending gateway API you need to sign up for sandboxing these API's which is available here [Upscale Lending App] (https://app.upscale.co.in)


1. **Ecommerce aka Seller:**
Ecommerce Links like those from Amazon,Ebay,Flipkart,etc can be opened directly into the App. User will be asked to open the links through Upscale App. Merchants POST on upscale Lending gateway checkout page of E-commerce Seller. A merchant can use the gateway login mechanism to authenticate user/consumers or can send data directly from the checkout by using our payment service API.

2. **Product Purchase:**
Buy With Upscale button will redirect user to Upscale Mobile App or Web App.The product details are obtained from E-Seller.This includes the Product Details and other information related to the buyer i.e. profile details and purchase history.In this mechanism a plugin is to be installed into the E-Seller systems.

3. **Application Gateway:**
Redirecting users from e-commerce websites, Upscale acts as a gateway to apply for a loan. On this gateway user clicks documents, passes through verifications and applies for loan.
* _Social Accounts Linking_ : User while creating his account will link his account with other social networks including Facebook, Google and LinkedIn.
* _OTP Verification_ : Mobile No verification after entering mobile no and email address. Later on at different stages the same mobile is used for signing the application and signing the application.The OTP verification is connected to Khosla Labs Verification API.There is also an email ID verification system in place.
* _eKYC Upload & Verification_ : User is asked to select the Identity Proofs and Clicks the image of documents keeping its corners sticked to camera marks. Using the Google Vision APIs all the text is recognized from the documents. Unique ID,Address, Name,Mobile No & other details are then fetched and verified using External APIs.
* _Photo ID_ : User clicks a selfie or select his gallery image.Also a photograph is extracted from the documents uploaded in other instances. Images from Social Accounts are also available and can be used as his account DP.
* _SMS/Email Integration_ : Upon application of loan the progress of the loan and various communication (confirmation, requests, etc) are sent from backend systems. These SMS/Emails are sent along the Lender’s line of Communication with Borrowers.
* _Loan Information_ : EMI, Principal, Downpayment, Tenure and Rate of Interest are calculated based on user entries and bank’s policies.This includes a smart algorithm which increase the chance of getting a loan approve, matching the right lender to borrower and vice versa. There is an EMI calculator which takes information in and gives the EMI chargeable.
  Accepting the terms and conditions for the loan terms user applies for a loan, enters OTP and his application is sent to bank through the backend.

4. **Bank Side Interaction**
Work on Borrower’s side is done, now comes the bank side interactions.This is taken care by a middle layer application and Backend systems. Based on the Loan Product applied, the channel partner receives a request for loan approval. On the Bank Side WebApp, a client A/C is opened with all required details and eKYC.A Pending Loan A/C is created with KYC and all details of loan A/C.
* _Loan Application_ : In the Borrower’s Profile ; Borrower’s complete residential, social and financial information is mentioned.Based on KYC Uploads, Social A/C Logins and Financial Data this profile will be cross validated with various online tools.There is a Precreated Loan A/C which includes all the details fetched from the borrower data. This includes Loan A/C No (created in accordance with the Lender’s Given format), Principal Amount, Product Price, Down payment , Processing Charges, EMI amount,EMI dates and other details requested by Lender.
* _Pre Approval Process_ : Loan is pre approved as soon as the lender’s criteria is fulfilled and all the requirements are fulfilled by borrower. Borrower is notified as the loan being pre-approved and under the process for approval/disbursal. Lender undertakes the process from pending stage, He accesses the loan portfolio from Bank WebApp or through his CBS systems. At all stages the Bank WebApp or his CBS systems are plugged in with the Upscale Mobile App.Bank employees follow up the leads generated, process the fetched info and take up the call of approving/rejecting.
* _Bank Underwriting Process_ : Lender follows its underwriting process in which the loan application is reviewed. The KYCs are processed and it goes forward with his verification process.*If the lender uses the Finocial as his lending solution, everything is integrated and followed along the lines of the preferences set by lender.These preferences include the configuration settings like Organisation, Payment options, Reports, Loan Products, permissions and other norms opted by lender.
* _Notifications & Tracking_ : At all steps the loan application is being tracked and status of the same is duly notified to borrower. At all stages the processing is real time, be it CIBIL report, Aadhaar Verification, PAN Verification, OTP,etc. All the steps are taken to reduce Turn Around Time(TAT) ; from Loan Application to Purchase Dispatch.To reduce TAT notifications are sent to bank employees for pushing the file through various departments fast and effectively. Verification process generally is swift and easy in case of consumer durables lending. At approval stage it is expected that the underwriter will look into the pre-verified data and moves file to approval stage.*In Finocial Verification processes maybe through telephonic Verification, Residence Verification and Field Verification. All such data is collected from lender which makes the application trackable.

5. **Payments Mechanism**
As soon as the lender approves the loan, borrower is asked to process the downpayment and EMI Payment Options. At these steps payments are being processed and distributed.
* _E-commerce Routing_ : E-commerce seller is linked with the approved in principal amount and borrower information (Address,etc). E-commerce seller is asked to connect the borrower to product purchase where he is asked to login with his E-seller A/C and order the product.
* _Downpayment_ : Down Payment is taken by Lender and same is communicated to upscale through the plugins.
* _EMI Payment Integrations_ : The recurring payments information is setup by taking the user through third party mechanisms like UPI, Stellar,etc.
* _Bank & E-seller Payment Gateway Integration_ : The disbursal amount is payable from Lender using the gateway solution included in the Bankside WebApp. This follows the similar payment mechanism as followed by the borrower. The payments are easily tracked with the Ledger Technology, keeping the solution secure and credible.


6. **Dashboard**
After disbursal of payments from lender’s end; the payments and loan formalities are to be completed using various links with Lenders and E-commerce channel.
* _Repayments Tracking_ : All Repayments information are present in this deck.This includes repayments history (due & paid) and gives notification before due dates.This keeps the borrower updated and informed about the EMI due.
* _Loan A/C Self Care_ : This displays all the information on profile and loan account. Other details like PAN, address,etc are displayed along.
* _Purchased Products Info_ : Previous purchased products which are financed through Upscale Gateway are displayed in here.Their Dispatch process,invoice,etc details are provided in this section.


*Part of Upscale Finocial Package








