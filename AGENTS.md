# PayZu Onboarding for the web: guide for AI agents

Official package to show, inside a web page, the opening of an account or the check of a person by the face. It works with any framework and has components for React 18 or later.

## Install

```bash
npm install @payzu/onboarding-web
```

## Where the link comes from

This package only shows a link. Your server creates the proposal with a server SDK ([Node.js](https://github.com/payzu/payzu-onboarding-node), [Python](https://github.com/payzu/payzu-onboarding-python), [PHP](https://github.com/payzu/payzu-onboarding-php), [Ruby](https://github.com/payzu/payzu-onboarding-ruby), [Java](https://github.com/payzu/payzu-onboarding-java) or [Go](https://github.com/payzu/payzu-onboarding-go)) and returns the link to the signed-in person.

The server registers the origin of the page once, exactly as the browser shows it (`https://app.example.com`), and creates the proposal with `embed.origin` equal to it. In production the page needs HTTPS.

## Show the registration

```ts
import { mount, requestMotionPermission } from '@payzu/onboarding-web';

export async function openRegistration(container: HTMLElement, embedUrl: string, refresh: () => void) {
  await requestMotionPermission(); // has to run on the click of the person
  container.style.height = '100dvh';
  const frame = mount({
    container,
    url: embedUrl,
    onEvent(event) {
      if (['submitted', 'decided', 'closed'].includes(event.type)) refresh(); // asks your server for the status
    },
  });
  return frame.unmount;
}
```

In React:

```tsx
import { AccountOpeningFrame } from '@payzu/onboarding-web/react';

<AccountOpeningFrame url={embedUrl} onEvent={handle} style={{ height: '100dvh' }} />;
```

For the face, use `mountFaceVerification` or `FaceVerificationFrame` with the `capture_url`. It ends in the event `closed`.

## Rules for the code you write

1. **No credential in the page.** Never put the service account, the token or a call to the API of PayZu in it. Ask your own server.
2. **The link is secret.** Keep it out of logs, analytics, session recordings and the address of the page, and pass it exactly as it came.
3. **The container needs a height.** Without it the registration does not appear.
4. **The screen does not decide.** An event only says what happened on the screen. Ask your server for the status before showing the result.
5. **Free the camera and the frame.** If the page sends `Permissions-Policy` or `Content-Security-Policy`, allow the origin of the link, as the README shows.
6. **Do not build the `iframe` by hand.** `mount` checks the link, the origin and the messages.
7. **Handle `error` with the code `page_load_timeout`**: the page did not open. Offer to try again. The other errors were already shown to the person.

## Read more

- Onboarding in one file: https://docs.payzu.com.br/onboarding/llms-full.txt
- OpenAPI: https://docs.payzu.com.br/openapi/onboarding.yaml
- Any page of the documentation as Markdown: add `.md` to its address
- Support: https://suporte.payzu.com.br

## Working on this code

- `npm install`, `npm run build`, `npm test`. The tests run on the build.
- `examples/web` is a page that works with the build.
- This repository receives one release at a time and does not take issues or pull requests.
