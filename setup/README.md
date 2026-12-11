<h1>
  <span class="headline">MEN Stack Debugging</span>
  <span class="subhead">Setup</span>
</h1>


**Learning objective:** Use this reference while running an existing MEN stack app.

## Open the reference

Read it on GitHub, or open the downloaded folder in VS Code. In VS Code, open `README.md` and choose **Open Preview**.

This repo contains reference pages. It does not have a server or dependencies to install.

## Run your app separately

In Git Bash on Windows or Terminal on macOS, enter your existing Fruits or Open House app folder. Confirm that `ls` shows its `package.json` and `server.js`.

```bash
npm install
npx nodemon server.js
```

If nodemon is missing, use [R02](../regular/starting-the-server/README.md#r02). If your entry file has another name, use that filename in the command.

Open the localhost address for the port your app uses. Keep the terminal visible while you reproduce the problem.

**Check setup:** A working page loads, and the terminal shows the app's startup message. For database features, also wait for a successful database connection.

## Search the reference

| Where | Search |
| --- | --- |
| A page on GitHub | Browser Find: Ctrl+F on Windows or Cmd+F on macOS |
| All files in VS Code | Ctrl+Shift+F on Windows or Cmd+Shift+F on macOS |

Search the stable part of the message, such as `Cast to ObjectId`, without your changing ID or file path.

[Home](../README.md)
