This code is designed to pull mailbox size information, mailbox details, and Office 365 sku information for a list of users specificed in an input CSV file. There is a sample file and a sample output in the repo.

# Pre-reqs
## Connect to Office 365 PowerShell
	https://docs.microsoft.com/en-us/office365/enterprise/powershell/connect-to-office-365-powershell
## Connect to Exachange Online without MFA	
	https://docs.microsoft.com/en-us/powershell/exchange/exchange-online/connect-to-exchange-online-powershell/connect-to-exchange-online-powershell?view=exchange-ps
## Connect to Exchange Online with MFA
	https://docs.microsoft.com/en-us/powershell/exchange/exchange-online/connect-to-exchange-online-powershell/mfa-connect-to-exchange-online-powershell?view=exchange-ps
	
	
# Notes:
Running the script in the same PowerShell window will result in onscreen warnings, however they are not issues but statements that sessions are already instantiated.

Please send feedback to [jase@sharepointlonghorn.com](mailto:jase@sharepointlonghorn.com)