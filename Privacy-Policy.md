# UbiChr Privacy Policy


## The Data 
UbiChr is an command-line like interpreter available in Chrome Web browser.
It offers a set of predefined commands and provides internal editor for custom command development.
Each command may be execute with arguments from: 
* direct input field
* selected text on current tab
* clipboard
* current tab location

All the data above is used for the purpose of each command. In most common scenario command sends request to website that the commands relies on.
For example if you want to look up "Rutger Hauer" on Wikipedia, UbiChr will create a request, send it, fetch the response and present it in a preview window. It doesn't differ much from typical web browsing.

As you can create your own commands using JavaScript UbiChr will keep them internally in your browser's local storage. 

**No data is being collected for logs, statistics or advertising.**

**In particular UbiChr is a HTML/JavaScript extension with no backend or dedicated data collection infrastructure.**


## Collecting Data
### What information does your product collect automatically?
UbiChr extension does not collect any of your data.
### Does UbiChr collect data logs?
No.
### Does UbiChr collect data about how people use it?
No. 
### Does UbiChr collect data directly from the user?
No. 
### Does UbiChr collect data through the permissions API?
No.
### When UbiChr collect data?
It doesn't.

## Using Data
### Why does UbiChr collect the data?
UbiChr doesn't collect the data. If it uses any data it is only when you execute the command.
### How is the data secured?
All the transferred data is send via HTTPS protocol. However your custom commands may behave differently.
### How is the data used?
Mostly by preparing AJAX requests to command related web services.
### How long does UbiChr keep the data? 
Your custom commands are stored in your [browser's local storage](https://developer.chrome.com/docs/apps/manifest/storage/) for as long as you have the extension installed. 

## Disclosing Data
### Do you pass the data on to third parties? If so, who?
If particular command relies on external webservice (ie. currency conversion) then data is send to such website/webservice.
No usage statistics are being collected.
### Do you sell the data?
No.

## User Access
### How can you check what data you have been collected?
No data is collected by UbiChr so there is no reason to check it.
