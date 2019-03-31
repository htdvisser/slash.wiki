In this example we'll show how to create a Slash command with Google Cloud Functions.

## Preparation

1. If you're new to Google Cloud Functions, you should first follow the [Quickstart](https://cloud.google.com/functions/docs/quickstart). 
2. Follow the preparation steps from the [README](https://github.com/htdvisser/slash/blob/master/README.md).  
    Register the desired commands with the **Request URL** `https://GCP_REGION-PROJECT_ID.cloudfunctions.net/SlashFun` (replacing `GCP_REGION` and `PROJECT_ID` with the GCP region and project ID you're using). Make sure to keep the `SLACK_SIGNING_SECRET` ready for later.

## Development

Start by creating a project folder. We'll be using Go 1.11 modules here, so you don't have to create this folder inside your GOPATH. Open a terminal in the project folder and initialize the module. I'll call it `slashfun`:

```sh
go mod init slashfun
```

We'll be using Google Cloud Functions with the Go 1.11 runtime, so edit the file `go.mod` to make sure that it specifies `go 1.11`:

```
module slashfun

go 1.11
```

Then we download our only dependency:

```sh
go get htdvisser.dev/slash
```

We'll start with the bare minimum in `slash.go`:

```go
package ping

import (
	"net/http"
	"os"

	"htdvisser.dev/slash"
)

var router = slash.NewRouter(os.Getenv("SLACK_SIGNING_SECRET"))

func Slash(w http.ResponseWriter, r *http.Request) {
	router.ServeHTTP(w, r)
}
```

## Deployment

Here we deploy our cloud function:

```
% gcloud functions deploy SlashFun --runtime go111 --trigger-http --memory 128MB --region europe-west1 --set-env-vars="SLACK_SIGNING_SECRET=[the copied secret]"

Deploying function (may take a while - up to 2 minutes)...done.                                                                                                                       
availableMemoryMb: 128
entryPoint: SlashFun
environmentVariables:
  SLACK_SIGNING_SECRET: [the copied secret]
httpsTrigger:
  url: https://europe-west1-htdvisser-dev.cloudfunctions.net/SlashFun
labels:
  deployment-tool: cli-gcloud
name: projects/htdvisser-dev/locations/europe-west1/functions/SlashFun
runtime: go111
...
```

## Calling the slash command

Now let's call the slash commands from Slack. I registered the `/ping` command, and when calling it, I get a response:

> **SlashFun** `APP`  
> Sorry @htdvisser, I don't know how to handle the `/ping` command.

That makes sense, because we didn't create this command yet. 

## Adding a slash command

Let's implement the `/ping` command in `ping.go`:

```go
package slashfun

import (
	"context"

	"htdvisser.dev/slash"
)

func init() {
	router.RegisterCommand("/ping", ping)
}

func ping(ctx context.Context, req slash.Request) interface{} {
	return map[string]interface{}{
		"response_type": "ephemeral",
		"text":          "pong!",
	}
}
```

After we redeploy the cloud function, we can try calling the `/ping` slash command from Slack again:

> **SlashFun** `APP`  
> pong!

There you go!

## Next Steps

- Do something with the command text in `req.Text()`.
- Make responses look nicer with [formatting](https://api.slack.com/messaging/composing/formatting).
- Make responses more personal by @mentioning the user: `fmt.Sprintf("<@%s>", req.UserID())`.
- Make responses really beautiful with [layout blocks](https://api.slack.com/messaging/composing/layouts).
- Add more Slash commands