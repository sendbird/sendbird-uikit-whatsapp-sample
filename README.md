# Sendbird UIKit WhatsApp Sample

Sendbird UIKit for React를 사용한 WhatsApp 스타일 채팅 샘플 앱입니다.

## Setup

1. 의존성 설치

```bash
npm install
```

2. `.env` 파일을 프로젝트 루트에 생성

```
VITE_APP_ID=<Sendbird App ID>
VITE_USER_ID=<User ID>
VITE_NICKNAME=<Nickname>
VITE_ACCESS_TOKEN=<Access Token>
```

Sendbird App ID는 [Sendbird Dashboard](https://dashboard.sendbird.com)에서 확인할 수 있습니다.

## Build with Claude Code or Codex

The [Sendbird Client Plugin](https://tools.docs.sendbird.com/plugins/client) is Sendbird's official plugin for Claude Code and Codex. It adds Sendbird Chat, UIKit, and Calls (1-to-1 voice and video calls) to iOS, Android, React, and React Native apps, writing code from Sendbird documentation and the Sendbird SDK installed in your project. Its source is at [sendbird/sendbird-client-plugin](https://github.com/sendbird/sendbird-client-plugin).

The [Sendbird CLI plugin](https://tools.docs.sendbird.com/plugins/cli) signs you in to Sendbird and manages your apps, users, and channels, and the Client Plugin can take the App ID from the app you choose there. The CLI plugin needs Node.js 22.23.4 or a later 22.x release, or 24.22.1 or a later 24.x release, and its setup installs the Sendbird CLI with npm if it is missing.

In Claude Code:

```bash
claude plugin marketplace add sendbird/sendbird-plugins
claude plugin install sendbird-client@sendbird
claude plugin install sendbird-cli@sendbird
```

Open this sample's folder in a new session and run `/sendbird-cli:sendbird-setup` to sign in and choose your app. Then ask for a feature, for example "restyle the channel list with our brand colors".

In Codex:

```bash
codex plugin marketplace add sendbird/sendbird-plugins
codex plugin add sendbird-client@sendbird
codex plugin add sendbird-cli@sendbird
```

Start a new session. When Codex shows **Hooks need review**, choose **Review hooks**, check what each hook runs, and press `t` to trust them. Then call `$sendbird-cli:sendbird-setup` in this sample's folder to sign in and choose your app, and ask for a feature, for example "restyle the channel list with our brand colors".

The Client Plugin runs local shell scripts as hooks. Review [What runs on your machine](https://github.com/sendbird/sendbird-client-plugin#what-runs-on-your-machine) before installing.

## Available Scripts

### `npm start`

개발 서버를 실행합니다. [http://localhost:3000](http://localhost:3000)에서 앱을 확인할 수 있습니다.

### `npm run build`

프로덕션용 번들을 `dist/` 폴더에 생성합니다.

### `npm run preview`

프로덕션 빌드를 로컬에서 미리보기합니다. `npm run build` 후 사용합니다.
