# aws-securityhub-integration-slack-go

AWS Lambda function that posts new AWS Security Hub v2 findings to a Slack
channel.

It reads Security Hub v2 findings in OCSF format only, not the ASFF findings of
Security Hub CSPM. To also close findings by rule, use
[aws-securityhubv2-bot](https://github.com/cruxstack/aws-securityhubv2-bot).

## Features

- Posts findings from GuardDuty, Inspector, Macie and other Security Hub sources
- Only new findings of medium severity or higher, and failed checks
- Messages show severity, source, category, account, resource and remediation
- A button opens the finding in the Security Hub console
- Console links can sign in through your AWS access portal
- Needs no AWS permissions beyond writing logs

## How it works

EventBridge invokes the function for each `Findings Imported V2` event. The
function posts the finding to Slack if it is `New` and either failed a
compliance check or has `Critical`, `High` or `Medium` severity. It drops the
rest.

## Usage

1. Create a Slack app from [the manifest](assets/slack/manifest.json), install
   it to your workspace and copy the bot token (`xoxb-...`).
2. Build the function:

   ```sh
   mkdir -p dist
   GOOS=linux GOARCH=amd64 CGO_ENABLED=0 go build -C cmd/lambda -o ../../dist/bootstrap
   cd dist && zip deployment.zip bootstrap
   ```

3. Create a Lambda function from `dist/deployment.zip` with runtime
   `provided.al2023`, handler `bootstrap` and architecture `x86_64`, and set
   the variables below. Its role needs only `AWSLambdaBasicExecutionRole`.
4. Create an EventBridge rule with this pattern and the function as its target:

   ```json
   {
     "source": ["aws.securityhub"],
     "detail-type": ["Findings Imported V2"]
   }
   ```

To cut volume, filter by severity or product in the same pattern, for example
`"detail": {"findings": {"severity": ["Critical", "High"]}}` or
`"detail": {"findings": {"metadata": {"product": {"name": ["GuardDuty"]}}}}`.

## Configuration

| Variable | Default | Description |
| --- | --- | --- |
| `APP_SLACK_TOKEN` | | Required. Slack bot token. |
| `APP_SLACK_CHANNEL` | | Required. Slack channel ID. |
| `APP_AWS_CONSOLE_URL` | `https://console.aws.amazon.com` | Base URL for console links. |
| `APP_AWS_ACCESS_PORTAL_URL` | | AWS access portal URL. With a role name, console links sign in through the portal. |
| `APP_AWS_ACCESS_ROLE_NAME` | | Role to sign in with through the portal. |
| `APP_AWS_SECURITYHUBV2_REGION` | finding's region | Region of the Security Hub v2 console to link to. |
| `APP_DEBUG_ENABLED` | `false` | Log each event. |

## Development

```sh
make test   # unit tests
make debug  # post the findings in fixtures/samples.json to Slack
```

`make debug` reads its settings from `.env`; copy `.env.example` to start.

## License

Apache-2.0. See [LICENSE](LICENSE).
