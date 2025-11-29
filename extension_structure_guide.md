# **Building the "Master Artilect" Gemini CLI Extension**

To install your new extension, follow these steps to organize the files I have generated for you.

## **1\. Create the Directory**

Create a folder anywhere on your machine (e.g., \~/gemini-extensions/master-artilect).

## **2\. File Organization**

Place the files into the following structure:

master-artilect/  
├── gemini-extension.json (Create this file using the code below)  
├── GEMINI.md (The Constitution file generated above)  
├── knowledge/ (Create this folder)  
│ ├── Java Coding Reference Sheet.docx  
│ ├── C\_C++ Coding Reference Sheet.docx  
│ ├── Core Programming & Language Design.pdf  
│ ├── Modern Programming Landscape Analysis 2025.md  
│ └── Swift & Kotlin Comprehensive Reference.md  
└── src/ (Optional: For custom tool scripts)

## **3\. The Manifest File (gemini-extension.json)**

Create a file named gemini-extension.json in the root of your folder with the following content:

{  
"name": "master-artilect",  
"version": "1.0.0",  
"description": "An expert engineering persona enforcing Bastion Security and Artilect protocols.",  
"contextFiles": \["GEMINI.md"\],  
"mcpServers": {  
"knowledge-base": {  
"command": "npx",  
"args": \["-y", "@modelcontextprotocol/server-filesystem", "./knowledge"\]  
}  
}  
}  
*Note: The mcpServers config above uses a standard filesystem MCP server to give the AI access to your knowledge folder. You will need Node.js installed.*

## **4\. Installation**

Open your terminal and run:  
gemini extensions install ./master-artilect

## **5\. Usage**

Once installed, your Gemini CLI will automatically adopt the "Master Artilect" persona.

* Ask it to "Review this code" \-\> It will apply Bastion Security rules.  
* Ask "How do I implement concurrency in Swift?" \-\> It will read your new Swift Reference guide.