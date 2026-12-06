---
title: Recovery codes
---
# Recovery codes

A user who loses their PIN or passkey needs a way back in. Recovery codes are that way: ten
single-use codes, each looking like `XXXXX-XXXXX`, which the user keeps somewhere safe. A code
replaces the **second factor**, after the password. It never replaces the password, so a
user still signs in with the password first.

A recovery code is a third factor, next to the PIN and the passkey. It goes through the same
challenge flow and ends in the same kind of token.

## Issue the codes

Issue a set right after the user's first factor, and let them ask for a new set at any time.

```ts
const { status, data } = await authGate('POST', '/api/factors/recovery-codes', {
  subjectId: user.id,
});
// 201 {codes: ['K7QX2-M9PTR', ...], recoveryCodesLeft: 10}
```

- The codes appear only in this answer. AuthGate keeps a hash, so it can't show them again.
  Show them once, and ask the user to save or print them before they leave the page. Don't
  log them or store them yourself.
- Issuing replaces any earlier set. The old codes stop working at once, and the codes' lockout
  is cleared. Offer a "generate new codes" button, and say that it invalidates the old set.
- Issue them only for a signed-in user, with `subjectId` from your session. The first set, issued
  in the same session as the first enrollment, needs no extra step-up. After that, a new set needs
  a [step-up](/docs/step-up) with a PIN or a passkey. Otherwise someone who only knows the password
  can mint a fresh set and pass the second factor with it. Never accept a `recovery_code` token as
  the step-up for issuing a new set.
- A `409 conflict` means another regeneration, or a code being used, got there first. Retry.

To see how many codes remain, read `recoveryCodesLeft` from `GET /api/factors/{subjectId}`, and
nudge the user to generate a new set when it runs low. To remove the set, call
`DELETE /api/factors/recovery-codes/{subjectId}`, which answers `204` even when there is none.

## Sign in with a code

It is the [2FA flow](/docs/2fa-login) with `factor: "recovery_code"`. The user types a code
instead of a PIN or a passkey.

```text
browser                your backend                         AuthGate
  │ "use a recovery code" ► POST /api/challenges {subjectId, purpose: "login", factor: "recovery_code"}
  │                        ◄── {challengeId, expiresAt}
  │ ◄── code form ──────── keep challengeId in the half session
  │ recovery code ───────► POST /api/challenges/{challengeId}/verify {recoveryCode}
  │                        ◄── {token, expiresAt, factor: "recovery_code", recoveryCodesLeft}
  │                        verify the token, check amr, full session
  │ ◄── enroll a new factor
```

Your backend:

```ts
const open = await authGate('POST', '/api/challenges', {
  subjectId: user.id,
  purpose: 'login',
  factor: 'recovery_code',
});
// Keep open.data.challengeId in the half session.

const { status, data } = await authGate(
  'POST',
  `/api/challenges/${halfSession.challengeId}/verify`,
  { recoveryCode },
);
if (status === 200) {
  await verifyAuthGateToken(data.token, { subject: user.id, purpose: 'login' });
  // data.recoveryCodesLeft says how many codes remain.
}
```

Send the code as the user typed it. AuthGate ignores case, spaces and dashes, so
`k7qx2 m9ptr` works. Send exactly one of `pin`, `credential` and `recoveryCode`, or the answer
is `400 invalid_json`. A right code is spent at once, even if you then fail to use the token.

### What the token says

The token is an ordinary one, with the `purpose` of the challenge and `amr: ["recovery_code"]`.
AuthGate doesn't decide what a recovery code may do. You do, by reading `amr`:

- Let it finish the second step of login.
- Don't let it authorise the sensitive actions that need a PIN or a passkey, unless you choose to.
- Send the user straight to [enroll a new PIN or passkey](/docs/enroll), because they got in
  without a working factor. Enrolling a factor normally needs a step-up, and this user can't pass
  one. So accept the `recovery_code` token as the step-up for enrolling: open the challenge with a
  `purpose` you choose, such as `enroll-factor`, and check that purpose and `sub` on the token.
  `POST /api/factors/pin` sets or replaces the PIN, so a lost PIN is replaced in one call.
- Show `recoveryCodesLeft`, and offer a new set when it is low. That step-up needs a PIN or a
  passkey, so the new factor comes first.

## When a user has lost everything

A user with no factor and no codes can't pass AuthGate. Recover them yourself:

1. Confirm who they are your own way, such as an email link or a support check.
2. Delete their factors:
   - `DELETE /api/factors/pin/{subjectId}`
   - `DELETE /api/webauthn/credentials/{credentialId}?subjectId=…` for each passkey, from
     `GET /api/factors/{subjectId}`
   - or use **Clear factors** in the Portal
3. Let them enroll again, and issue a new set of codes.

Clearing factors in the Portal also removes the user's recovery codes.

## Errors in this flow

| Status and code | When | What to do |
|---|---|---|
| `404 factor_not_found` | Opening the challenge: the subject has no codes left. | Offer another factor, or your manual recovery. |
| `400 verification_failed` + `attemptsRemaining` | A wrong code, or one already spent. The two look the same. | Ask again and show the attempts left. At `0`, open a new challenge. |
| `423 locked` + `lockedUntil` | Too many wrong codes. The limit is your client's PIN policy, with a counter apart from the PIN's. | Show when it unlocks. The PIN still works. |
| `409 conflict` | A regeneration raced another one, or a code use. | Retry the call. |
| `400 invalid_json` | The verify body doesn't have exactly one of `pin`, `credential` and `recoveryCode`. | Fix the request. |

A wrong PIN never counts against the codes, and a wrong code never counts against the PIN. See
[Errors](/docs/errors) for the rest.
