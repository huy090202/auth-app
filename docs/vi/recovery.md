---
title: Mã khôi phục
---
# Mã khôi phục

User mất PIN hoặc passkey thì cần một đường quay lại tài khoản. Mã khôi phục là đường đó: mười mã
dùng một lần, mỗi mã có dạng `XXXXX-XXXXX`, để user cất ở chỗ an toàn. Mã khôi phục thay cho
**yếu tố thứ hai**, sau bước mật khẩu. Nó không thay mật khẩu, nên user vẫn phải đăng nhập bằng
mật khẩu trước.

Mã khôi phục là yếu tố thứ ba, bên cạnh PIN và passkey. Nó đi qua đúng flow challenge quen thuộc và
cho ra token cùng loại.

## Cấp mã

Cấp một bộ mã ngay sau khi user đăng ký yếu tố đầu tiên, và cho họ xin bộ mới bất cứ lúc nào.

```ts
const { status, data } = await authGate('POST', '/api/factors/recovery-codes', {
  subjectId: user.id,
});
// 201 {codes: ['K7QX2-M9PTR', ...], recoveryCodesLeft: 10}
```

- Các mã chỉ xuất hiện trong câu trả lời này. AuthGate chỉ giữ hash nên không thể hiện lại. Hãy hiện
  mã đúng một lần, và nhắc user lưu hoặc in ra trước khi rời trang. Đừng ghi mã vào log và đừng tự
  lưu.
- Cấp mới sẽ thay bộ cũ. Mã cũ hết dùng được ngay, và trạng thái khoá của các mã được xoá. Hãy làm
  nút "tạo mã mới", và nói rõ rằng nút này làm bộ cũ vô hiệu.
- Chỉ cấp cho user đã đăng nhập, với `subjectId` lấy từ session. Bộ đầu tiên, cấp trong cùng session
  với lần đăng ký yếu tố đầu tiên, không cần thêm step-up. Từ bộ thứ hai trở đi, cấp mới phải qua
  [step-up](/docs/step-up) bằng PIN hoặc passkey. Nếu không, người chỉ biết mật khẩu có thể tự tạo bộ
  mã mới rồi qua luôn yếu tố thứ hai. Đừng bao giờ chấp nhận token `recovery_code` làm step-up để cấp
  bộ mã mới.
- `409 conflict` nghĩa là một lần tạo mới khác, hoặc một lần dùng mã, vừa chạy trước. Gọi lại.

Muốn biết còn bao nhiêu mã, đọc `recoveryCodesLeft` từ `GET /api/factors/{subjectId}`, và gợi ý user
tạo bộ mới khi sắp hết. Muốn gỡ cả bộ mã, gọi `DELETE /api/factors/recovery-codes/{subjectId}`. Call
này trả `204` kể cả khi không có bộ nào.

## Đăng nhập bằng mã

Đây là [flow 2FA](/docs/2fa-login) với `factor: "recovery_code"`. User nhập mã thay cho PIN hoặc
passkey.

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

Backend của bạn:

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

Cứ gửi mã đúng như user gõ. AuthGate bỏ qua chữ hoa chữ thường, dấu cách và dấu gạch ngang, nên
`k7qx2 m9ptr` vẫn dùng được. Gửi đúng một trong ba field `pin`, `credential` và `recoveryCode`, nếu
không sẽ nhận `400 invalid_json`. Mã đúng bị vô hiệu ngay, kể cả khi sau đó bạn không dùng được
token.

### Token nói gì

Token là token bình thường, mang `purpose` của challenge và `amr: ["recovery_code"]`. AuthGate không
quyết định mã khôi phục được làm gì, bạn quyết bằng cách đọc `amr`:

- Cho nó hoàn tất bước thứ hai của login.
- Đừng để nó cho phép các thao tác nhạy cảm vốn đòi PIN hoặc passkey, trừ khi bạn chủ động chọn vậy.
- Đưa user thẳng tới bước [đăng ký PIN hoặc passkey mới](/docs/enroll), vì họ vào được mà chưa có
  yếu tố nào dùng được. Đăng ký yếu tố thường đòi step-up, mà user này không qua được. Vì vậy hãy chấp
  nhận token `recovery_code` làm step-up cho việc đăng ký: mở challenge với một `purpose` bạn tự chọn,
  ví dụ `enroll-factor`, rồi kiểm tra đúng purpose và `sub` trên token. `POST /api/factors/pin` đặt
  mới hoặc thay PIN, nên PIN bị mất được thay chỉ bằng một call.
- Hiện `recoveryCodesLeft`, và mời tạo bộ mới khi còn ít. Bước step-up đó cần PIN hoặc passkey, nên
  yếu tố mới phải có trước.

## Khi user mất sạch

User không còn yếu tố nào và hết mã thì không qua được AuthGate. Bạn tự khôi phục cho họ:

1. Xác minh họ là ai theo cách của bạn, ví dụ link gửi qua email hoặc một bước kiểm tra của bộ phận
   hỗ trợ.
2. Xoá các yếu tố của họ:
   - `DELETE /api/factors/pin/{subjectId}`
   - `DELETE /api/webauthn/credentials/{credentialId}?subjectId=…` cho từng passkey, lấy danh sách từ
     `GET /api/factors/{subjectId}`
   - hoặc bấm **Clear factors** trên Portal
3. Cho họ đăng ký lại, rồi cấp bộ mã mới.

Clear factors trên Portal cũng xoá luôn mã khôi phục của user.

## Lỗi trong flow này

| Status và mã | Khi nào | Nên làm gì |
|---|---|---|
| `404 factor_not_found` | Lúc mở challenge: subject không còn mã nào. | Đề nghị yếu tố khác, hoặc quy trình khôi phục thủ công của bạn. |
| `400 verification_failed` + `attemptsRemaining` | Mã sai, hoặc mã đã dùng. Hai trường hợp này trông giống hệt nhau. | Hỏi lại và cho user biết còn mấy lượt. Về `0` thì mở challenge mới. |
| `423 locked` + `lockedUntil` | Nhập sai mã quá nhiều lần. Giới hạn lấy từ PIN policy của client, nhưng bộ đếm tách riêng với PIN. | Báo khi nào mở lại. PIN vẫn dùng được. |
| `409 conflict` | Một lần tạo mã mới chạy đua với lần khác, hoặc với một lần dùng mã. | Gọi lại. |
| `400 invalid_json` | Body verify không có đúng một trong `pin`, `credential` và `recoveryCode`. | Sửa request. |

Sai PIN không tính vào mã khôi phục, và sai mã khôi phục không tính vào PIN. Các lỗi còn lại xem ở
[Xử lý lỗi](/docs/errors).
