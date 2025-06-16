**[文件連結]**(https://github.com/3dw/auto30/commit/be8cd7f91201eabc7393e1ce447ebc40a4ea703f#diff-a91a5f0d25cfddc57a4f37faffe84cd479f55e64223df16f9aa063a7cec165e6)
# Auto30 專案：Flutter Web Google 登入技術說明

## 目標

說明本專案（auto30）在 Flutter Web 平台下 Google 登入的完整技術脈絡、程式碼邏輯與注意事項，協助協作者理解與維護。

---

## 1. 背景與官方建議

- **Flutter Web Google 登入** 需同時整合 `firebase_auth` 與 Google OAuth。
- 2024 年新版 Google Identity Services (GIS) 推出後：
  - `google_sign_in` 套件的 Web 端 `signIn()` 方法已被標註為 deprecated，且不保證能取得 idToken。
  - 官方建議 Web 端應**直接用 GIS JS API 產生 Google 按鈕**，並用 JS interop 取得 id_token，再交給 Firebase Auth。
  - 參考：[google_sign_in_web 官方說明](https://pub.dev/packages/google_sign_in_web)

---

## 2. 登入流程總覽

1. **Web 端**：
   - 由 Google 官方 JS API 產生 Google 樣式登入按鈕（GSI Button）。
   - 使用 JS interop 取得 Google 回傳的 id_token。
   - 用 `firebase_auth` 的 `signInWithCredential` 交換 Firebase 使用者。
2. **行動端/桌面端**：
   - 使用原生 `google_sign_in` 流程。

---

## 3. 主要程式碼邏輯

### (A) web/index.html

```html
<!-- 在 <head> 區塊加入 Google GSI script -->
<script src="https://accounts.google.com/gsi/client" async defer></script>
```

---

### (B) lib/features/auth/google_sign_in_button.dart

- Web 端：用 JS interop 產生 GSI 按鈕，監聽 callback 取得 id_token，交給 Firebase Auth。
- 行動端：用原生 google_sign_in 流程。

```dart
import 'package:flutter/foundation.dart' show kIsWeb;
import 'package:flutter/material.dart';
import 'dart:ui_web' as ui;
import 'dart:html' as html;
import 'dart:js' as js;
import 'package:firebase_auth/firebase_auth.dart';
import 'package:google_sign_in/google_sign_in.dart';

class GoogleSignInButton extends StatefulWidget {
  final String webClientId;
  final void Function(User?) onSignIn;

  const GoogleSignInButton({
    super.key,
    required this.webClientId,
    required this.onSignIn,
  });

  @override
  State<GoogleSignInButton> createState() => _GoogleSignInButtonState();
}

class _GoogleSignInButtonState extends State<GoogleSignInButton> {
  @override
  void initState() {
    super.initState();
    if (kIsWeb) {
      // 註冊 view factory
      ui.platformViewRegistry.registerViewFactory(
        'gsi_button_html',
        (int viewId) => html.DivElement()..id = 'gsi_button',
      );

      // 渲染 GSI 按鈕
      Future.delayed(const Duration(milliseconds: 100), () {
        js.context.callMethod('eval', ["""
          if (window.google && window.google.accounts && window.google.accounts.id) {
            window.google.accounts.id.initialize({
              client_id: '${widget.webClientId}',
              callback: (response) => {
                window.dispatchEvent(new CustomEvent('gsi_callback', {detail: response.credential}))
              }
            });
            window.google.accounts.id.renderButton(
              document.getElementById('gsi_button'),
              { theme: 'outline', size: 'large', width: 240 }
            );
          }
        """]);
      });

      // 監聽 GSI callback
      html.window.addEventListener('gsi_callback', (event) async {
        final customEvent = event as html.CustomEvent;
        final idToken = customEvent.detail;
        if (idToken != null) {
          try {
            final credential = GoogleAuthProvider.credential(idToken: idToken);
            final userCredential = await FirebaseAuth.instance.signInWithCredential(credential);
            widget.onSignIn(userCredential.user);
          } catch (e) {
            widget.onSignIn(null);
          }
        }
      });
    }
  }

  @override
  Widget build(BuildContext context) {
    if (kIsWeb) {
      return SizedBox(
        width: 240,
        height: 50,
        child: HtmlElementView(viewType: 'gsi_button_html'),
      );
    } else {
      // 手機/桌面用原生按鈕
      return ElevatedButton.icon(
        icon: const Icon(Icons.login),
        label: const Text('Google 登入'),
        onPressed: () async {
          final googleSignIn = GoogleSignIn();
          final account = await googleSignIn.signIn();
          if (account != null) {
            final googleAuth = await account.authentication;
            final credential = GoogleAuthProvider.credential(
              accessToken: googleAuth.accessToken,
              idToken: googleAuth.idToken,
            );
            final userCredential = await FirebaseAuth.instance.signInWithCredential(credential);
            widget.onSignIn(userCredential.user);
          } else {
            widget.onSignIn(null);
          }
        },
      );
    }
  }
}
```

---

### (C) lib/features/auth/login_page.dart

- 使用新版 GoogleSignInButton，webClientId 傳入 Google OAuth2 Web Client ID。

```dart
GoogleSignInButton(
  webClientId: '你的 Google OAuth2 Web Client ID',
  onSignIn: (user) async {
    if (user != null) {
      if (mounted) {
        ScaffoldMessenger.of(context).showSnackBar(
          SnackBar(
            content: Text('歡迎回來，${user.displayName ?? '用戶'}！'),
            backgroundColor: Colors.green,
            duration: const Duration(seconds: 2),
          ),
        );
        Navigator.pushReplacement(
          context,
          MaterialPageRoute(
            builder: (context) => const WelcomePage(),
          ),
        );
      }
    } else {
      if (mounted) {
        ScaffoldMessenger.of(context).showSnackBar(
          const SnackBar(
            content: Text('Google 登入失敗'),
            backgroundColor: Colors.red,
          ),
        );
      }
    }
  },
),
```

---

## 4. 技術重點與注意事項

- **Web 端**：
  - 不再直接呼叫 `google_sign_in.signIn()`，而是用 GSI JS API 產生按鈕。
  - 透過 JS interop 取得 id_token，交給 Firebase Auth。
  - 這是 2024 年 Google 官方建議的安全做法。
- **行動端/桌面端**：
  - 維持原生 `google_sign_in` 流程。
- **安全性**：
  - Web 端 id_token 只在前端與 Firebase Auth 交換，不會外洩。
- **維護建議**：
  - 若 Google 登入流程有異動，請優先查閱 [google_sign_in_web 官方說明](https://pub.dev/packages/google_sign_in_web) 與 [Google Identity Services 官方文件](https://developers.google.com/identity/gsi/web/guides/overview)。

---

## 5. 參考連結

- [google_sign_in_web 官方說明](https://pub.dev/packages/google_sign_in_web)
- [Google Identity Services 官方文件](https://developers.google.com/identity/gsi/web/guides/overview)
- [Firebase Auth 官方文件](https://firebase.google.com/docs/auth/web/google-signin)

---

如有疑問，請聯絡專案維護者或查閱上述官方文件。 