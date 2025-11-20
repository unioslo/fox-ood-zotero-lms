# Zotero AI

Zotero AI is an Open OnDemand application that launches an interactive environment wher you can explore/analyze scientific literature using LM Studio. The setup combines:

- **Zotero** for managing research papers and references.
- **LM Studio** for running local large-language-model inference.
- **Zotero Model Context Protocol (MCP) server** enabling LM Studio to query the backend Zotero database. 

![Screenshot](assets/images/zotero-ai.png)


## Setup
You can run the app in CPU-only or GPU mode. Note that CPU mode works, but it is noticeably slower. It is recommended to set a working directory other than $HOME directory. The initial setup needs a bit of space, roughly 12 GB for the first batch of packages. So make sure the directory you choose has enough space. The first time you run the app, you will need to go through a few manual steps. This is just a one-time configuration and future runs will pick up your saved settings automatically. Since the app is still a proof of concept, we haven't added full automation. Automating these manual steps is something we might look at as a future improvement, but for now, just follow this one-time setup.:

1. **Connect zotero to your database you copied**: Start by copying your Zotero data folder to EduCloud storage. Once it is there, point Zotero to that folder. You can follow the official instructions at https://www.zotero.org/support/zotero_data (under section “Restoring Your Zotero Data From a Backup”).

2. **Enable Zotero Local HTTP API**: In the Zotero app, go to
   **Edit -> Settings -> Advanced** and enable "Allow other applications on this computer to communicate with Zotero" option.

3. **Configure the MCP Server in LM Studio**: LM Studio supports custom MCP servers, and the app sets up a default one for you. You can always change it later if you want. Currently, the app is using the Zotero MCP server provided at https://github.com/54yyyu/zotero-mcp. You may also add additional MCP servers as needed for your workflow. Setting up the MCP server configuration (https://lmstudio.ai/docs/app/mcp) can be done using the LMStudio UI interface. Use the **Program** tab and click **Install > Edit mcp.json**. Use the following JSON inside LM Studio and make sure to replace <WORKING_DIRECTORY> with the path to your own working directory (the one you set when starting the app).

```json
{
  "mcpServers": {
    "zotero": {
      "command": "<WORKING_DIRECTORY>/zotero_env/bin/zotero-mcp",
      "args": [
        "serve"
      ],
      "env": {
        "ZOTERO_LOCAL": "true"
      }
    }
  }
}
```

---

## Workflow

Once the app starts up, it will automatically set up the virtual environments it needs and launch all the required tools. It is a prerequisite that you understand how to use LM Studio (https://lmstudio.ai/docs/app). You can download and try different models easily using the LM Studio interface. Documentation related to downloading models available at https://lmstudio.ai/docs/app/basics/download-model. Note that when downloading models, make sure to choose a folder with enough space and set it as your model directory. Instructions for this are documented at https://lmstudio.ai/docs/app/basics/download-model#changing-the-models-directory.

### Example prompts
Within LM Studio, you can run prompts such as:

> “Summarize the methodology of *Paper XYZ* from my Zotero library.”

> “Compare all papers in my 'Brain Research' collection.”


The MCP connector retrieves metadata or PDF text from Zotero and passes it to the AI model.

---

## References
[https://lmstudio.ai/docs/app](https://lmstudio.ai/docs/app)

[https://github.com/54yyyu/zotero-mcp](https://github.com/54yyyu/zotero-mcp)

