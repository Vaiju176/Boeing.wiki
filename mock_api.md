S.No API Name System Mocked HTTP Method Endpoint Path Test URL Lambda Function Name Description Path/Query Parameters Payload
1 List Unread Messages Microsoft Graph (Outlook) GET /messages https://ohwryk8aa1.execute-api.eu-north
1.amazonaws.com/messages
PSC-get-messages Returns all unread messages from the mock mailbox, in 
Graph API response shape.
None None (GET request, no body)
2 Get Single Message + Attachments Microsoft Graph (Outlook) GET /messages/{messageId} https://ohwryk8aa1.execute-api.eu-north
1.amazonaws.com/messages/AAMkAGI1AAA-msg
001
PSC-get-message-lookup Returns full message body and attachment metadata for 
one message ID.
messageId (path) None (GET request, no body)
3 Reply to Message Microsoft Graph (Outlook) POST /messages/{messageId}/reply https://abc123xyz.execute-api.us-east
1.amazonaws.com/messages/AAMkAGI1AAA-msg
001/reply
PSC-reply-to-message Sends an approved reply into the same email thread. messageId (path) { "comment": "your reply text" }
S.No API Name System Mocked HTTP Method Endpoint Path Test URL Lambda Function Name Description Path/Query Parameters Payload
4 Ariba PO Lookup SAP Ariba GET /ariba/po/{poNumber} https://1ppebaf9yd.execute-api.eu-north
1.amazonaws.com/ariba/po/4500123456
PSC-ariba-mock-lookup Returns Purchase Order details: vendor, status, amount, 
line items.
poNumber (path) None (GET request, no body)
5 Ariba Invoice Lookup SAP Ariba GET /ariba/invoice/{invoiceNumber} https://1ppebaf9yd.execute-api.eu-north
1.amazonaws.com/ariba/invoice/INV-10234
PSC-ariba-mock-lookup Returns invoice details plus goods receipt and 3-way 
match reconciliation status.
invoiceNumber (path) None (GET request, no body)
S.No API Name System Mocked HTTP Method Endpoint Path Test URL Lambda Function Name Description Path/Query Parameters Payload
6 S/4HANA Payment Status Lookup SAP S/4HANA GET /s4/payment-status/{invoiceNumber} https://dsdoaephue.execute-api.eu-north
1.amazonaws.com/s4/payment-block/INV-55678
PSC-s4hana-mock-lookup Returns current payment status and scheduled payment 
date for an invoice.
invoiceNumber (path) None (GET request, no body)
7 S/4HANA Payment Block Lookup SAP S/4HANA GET /s4/payment-block/{invoiceNumber} https://dsdoaephue.execute-api.eu-north
1.amazonaws.com/s4/payment-block/INV-55678
PSC-s4hana-mock-lookup Returns the block reason/code if a payment is currently 
blocked.
invoiceNumber (path) None (GET request, no body)
8 S/4 HANA Payment Release SAP S/4HANA POST /s4hana/payment-release/{invoiceNumber} https://dsdoaephue.execute-api.eu-north
1.amazonaws.com/s4/payment-release/INV-55678
PSC-s4hana-mock-release Mocks SAP S/4HANA's payment-release action to unblock 
a previously blocked invoice.
None { 
"releasedBy": "ap.team@company.com", 
"reason": "Quantity confirmed with warehouse." 
}
S.No API Name System Mocked HTTP Method Endpoint Path Lambda Function Name Description Path/Query Parameters Payload
8 BW Reference Data Lookup SAP BW GET /bw/reference-data?type= https://fz59llzdrl.execute-api.eu-north
1.amazonaws.com/bw/reference-data?type=vendor
PSC-bw-mock-lookup Returns reference records (vendor, GL account, or cost 
center) by type.
type (query string: vendor | gl | cost
center)
None (GET request, no body)
9 BW Financial Summary Lookup SAP BW GET /bw/financial-summary/{poNumber} https://fz59llzdrl.execute-api.eu-north
1.amazonaws.com/bw/financial
summary/4500987654
PSC-bw-mock-lookup Returns aggregated committed/invoiced/paid amounts 
and budget status for a PO.
poNumber (path) None (GET request, no body)
S.No API Name System Mocked HTTP Method Endpoint Path Lambda Function Name Description Path/Query Parameters Payload
10 PR/ITAR Context Lookup Internal Compliance Tool GET /pr-itar/context/{poNumber} PSC-pr-itar-mock-lookup Returns the linked Purchase Requisition and ITAR export
control flag for a PO.
poNumber (path) None (GET request, no body)
MODULE: Microsoft Graph (Outlook Mailbox)
MODULE: SAP Ariba
MODULE: SAP S/4HANA
MODULE: SAP BW
MODULE: PR/ITAR Compliance Tool
#
 Sensitivity: Internal`S.No API Name System Mocked HTTP Method Endpoint Path Test URL Lambda Function Name Description Path/Query Parameters Payload
1 List Unread Messages Microsoft Graph (Outlook) GET /messages https://ohwryk8aa1.execute-api.eu-north
1.amazonaws.com/messages
PSC-get-messages Returns all unread messages from the mock mailbox, in 
Graph API response shape.
None None (GET request, no body)
2 Get Single Message + Attachments Microsoft Graph (Outlook) GET /messages/{messageId} https://ohwryk8aa1.execute-api.eu-north
1.amazonaws.com/messages/AAMkAGI1AAA-msg
001
PSC-get-message-lookup Returns full message body and attachment metadata for 
one message ID.
messageId (path) None (GET request, no body)
3 Reply to Message Microsoft Graph (Outlook) POST /messages/{messageId}/reply https://abc123xyz.execute-api.us-east
1.amazonaws.com/messages/AAMkAGI1AAA-msg
001/reply
PSC-reply-to-message Sends an approved reply into the same email thread. messageId (path) { "comment": "your reply text" }
S.No API Name System Mocked HTTP Method Endpoint Path Test URL Lambda Function Name Description Path/Query Parameters Payload
4 Ariba PO Lookup SAP Ariba GET /ariba/po/{poNumber} https://1ppebaf9yd.execute-api.eu-north
1.amazonaws.com/ariba/po/4500123456
PSC-ariba-mock-lookup Returns Purchase Order details: vendor, status, amount, 
line items.
poNumber (path) None (GET request, no body)
5 Ariba Invoice Lookup SAP Ariba GET /ariba/invoice/{invoiceNumber} https://1ppebaf9yd.execute-api.eu-north
1.amazonaws.com/ariba/invoice/INV-10234
PSC-ariba-mock-lookup Returns invoice details plus goods receipt and 3-way 
match reconciliation status.
invoiceNumber (path) None (GET request, no body)
S.No API Name System Mocked HTTP Method Endpoint Path Test URL Lambda Function Name Description Path/Query Parameters Payload
6 S/4HANA Payment Status Lookup SAP S/4HANA GET /s4/payment-status/{invoiceNumber} https://dsdoaephue.execute-api.eu-north
1.amazonaws.com/s4/payment-block/INV-55678
PSC-s4hana-mock-lookup Returns current payment status and scheduled payment 
date for an invoice.
invoiceNumber (path) None (GET request, no body)
7 S/4HANA Payment Block Lookup SAP S/4HANA GET /s4/payment-block/{invoiceNumber} https://dsdoaephue.execute-api.eu-north
1.amazonaws.com/s4/payment-block/INV-55678
PSC-s4hana-mock-lookup Returns the block reason/code if a payment is currently 
blocked.
invoiceNumber (path) None (GET request, no body)
8 S/4 HANA Payment Release SAP S/4HANA POST /s4hana/payment-release/{invoiceNumber} https://dsdoaephue.execute-api.eu-north
1.amazonaws.com/s4/payment-release/INV-55678
PSC-s4hana-mock-release Mocks SAP S/4HANA's payment-release action to unblock 
a previously blocked invoice.
None { 
"releasedBy": "ap.team@company.com", 
"reason": "Quantity confirmed with warehouse." 
}
S.No API Name System Mocked HTTP Method Endpoint Path Lambda Function Name Description Path/Query Parameters Payload
8 BW Reference Data Lookup SAP BW GET /bw/reference-data?type= https://fz59llzdrl.execute-api.eu-north
1.amazonaws.com/bw/reference-data?type=vendor
PSC-bw-mock-lookup Returns reference records (vendor, GL account, or cost 
center) by type.
type (query string: vendor | gl | cost
center)
None (GET request, no body)
9 BW Financial Summary Lookup SAP BW GET /bw/financial-summary/{poNumber} https://fz59llzdrl.execute-api.eu-north
1.amazonaws.com/bw/financial
summary/4500987654
PSC-bw-mock-lookup Returns aggregated committed/invoiced/paid amounts 
and budget status for a PO.
poNumber (path) None (GET request, no body)
S.No API Name System Mocked HTTP Method Endpoint Path Lambda Function Name Description Path/Query Parameters Payload
10 PR/ITAR Context Lookup Internal Compliance Tool GET /pr-itar/context/{poNumber} PSC-pr-itar-mock-lookup Returns the linked Purchase Requisition and ITAR export
control flag for a PO.
poNumber (path) None (GET request, no body)
MODULE: Microsoft Graph (Outlook Mailbox)
MODULE: SAP Ariba
MODULE: SAP S/4HANA
MODULE: SAP BW
MODULE: PR/ITAR Compliance Tool
#
 Sensitivity: Internal# `