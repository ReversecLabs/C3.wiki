# Slack Channel Readme

## Setup

Prior to using Slack as a channel within C3, the steps below must be taken. In total, this process takes roughly 5 minutes.
1. Create a workspace
2. Create/Build a new "App" tied to the workspace
3. Give the app the correct permissions
4. Install the app to the workspace
5. Copy the xoxp API token for use within C3.

Step 1 is trivial, all that is required is a valid email address.

#### Create an App
The Slack API created within C3 uses "Apps" to communicate. An App must be tied to a workspace, and given the correct permissions for the Slack channel to work.

Having created a workspace, browse to https://api.slack.com and click "Start Building" in the centre of the screen. You should be presented with the following screen:

![create_app.png](uploads/3134013349aed9c9dde96aa393cb8145/create_app.png.jpg)

Here we have specified a new Slack App called "SlackC3App" that will belong to the "slackc3test" channel.

#### Adding App Permissions and Installing
Directly after creation of the app, we must now give it the correct permissions within the "slackc3test" channel. To do this, click on the "Permissions" option within the "Basic Information" tab of the app (this screen is presented after creating the app).

In Slack, permissions are known as "scopes". Within the "Permissions" tab a section called "Scopes" exists, as shown below:

![scopes.png](uploads/8e1240e04be128ded44c8622b2dd7e19/scopes.png.jpg)

The Slack Channel within C3 requires the following permissions:
* files:read
* files:write:user
* chat:write:bot
* chat:write:user
* channels:history
* channels:read
* channels:write

Once added, click "Save Changes". At the top of the page, an "Install App to Workspace" button should be highlighted in green, click this next. This should redirect you to the screen shown below:

![app_install.png](uploads/1215a5796cd79ab8d64dfd61280f6f8e/app_install.png.jpg)

Click "Authorize" and you will be redirected back to the "Permissions" screen, where an XOXP API token will be displayed. This token is what the Slack C3 channel needs to interact with Slack's API.

## Testing

A Slack workspace has been created with two Apps to allow quick testing. Credentials for this workspace, as well as the XOXP API tokens, can be provided on request.
