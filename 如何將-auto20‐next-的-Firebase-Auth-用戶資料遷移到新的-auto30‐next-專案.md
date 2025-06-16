如何將 auto20-next 的 Firebase Auth 用戶資料遷移到新的 auto30-next 專案。以下是詳細的步驟：

1. **使用 Firebase Auth REST API 導出用戶資料**：

首先，我們需要從舊專案導出所有用戶資料。您可以使用 Firebase Admin SDK 來完成這個任務。以下是具體步驟：

```javascript
// 使用 Node.js 腳本導出用戶
const admin = require('firebase-admin');
const fs = require('fs');

// 初始化舊專案的 Admin SDK
const serviceAccount = require('./path-to-shackhand-autolearn-service-account.json');
admin.initializeApp({
  credential: admin.credential.cert(serviceAccount)
});

async function exportUsers() {
  try {
    // 獲取所有用戶
    const listUsersResult = await admin.auth().listUsers();
    const users = listUsersResult.users;
    
    // 將用戶資料保存到文件
    fs.writeFileSync('users.json', JSON.stringify(users, null, 2));
    console.log('用戶資料已導出到 users.json');
  } catch (error) {
    console.error('導出用戶時發生錯誤:', error);
  }
}

exportUsers();
```

2. **準備遷移腳本**：

創建一個遷移腳本來將用戶導入到新專案：

```javascript
const admin = require('firebase-admin');
const fs = require('fs');

// 初始化新專案的 Admin SDK
const newServiceAccount = require('./path-to-auto30-next-service-account.json');
admin.initializeApp({
  credential: admin.credential.cert(newServiceAccount)
});

async function importUsers() {
  try {
    // 讀取導出的用戶資料
    const users = JSON.parse(fs.readFileSync('users.json', 'utf8'));
    
    // 批量導入用戶
    for (const user of users) {
      try {
        await admin.auth().createUser({
          email: user.email,
          emailVerified: user.emailVerified,
          password: user.passwordHash, // 注意：密碼哈希可能無法直接遷移
          displayName: user.displayName,
          photoURL: user.photoURL,
          disabled: user.disabled,
          metadata: user.metadata,
          customClaims: user.customClaims
        });
        console.log(`成功導入用戶: ${user.email}`);
      } catch (error) {
        console.error(`導入用戶 ${user.email} 時發生錯誤:`, error);
      }
    }
  } catch (error) {
    console.error('導入用戶時發生錯誤:', error);
  }
}

importUsers();
```

3. **處理密碼遷移**：

由於安全原因，Firebase 不允許直接遷移密碼哈希。您有兩個選擇：

a) **使用臨時密碼方案**：
```javascript
async function importUsersWithTempPassword() {
  const users = JSON.parse(fs.readFileSync('users.json', 'utf8'));
  
  for (const user of users) {
    try {
      // 生成臨時密碼
      const tempPassword = Math.random().toString(36).slice(-8);
      
      await admin.auth().createUser({
        email: user.email,
        password: tempPassword,
        // ... 其他用戶資料
      });
      
      // 發送密碼重置郵件
      await admin.auth().generatePasswordResetLink(user.email);
      
      console.log(`已為用戶 ${user.email} 設置臨時密碼並發送重置郵件`);
    } catch (error) {
      console.error(`處理用戶 ${user.email} 時發生錯誤:`, error);
    }
  }
}
```

b) **使用自定義身份驗證**：
```javascript
// 在舊系統中實現自定義身份驗證
async function verifyUserAndMigrate(email, password) {
  // 在舊系統中驗證用戶
  const oldUser = await oldAdmin.auth().getUserByEmail(email);
  
  // 如果驗證成功，在新系統中創建用戶
  await newAdmin.auth().createUser({
    email: email,
    password: password, // 使用用戶提供的密碼
    // ... 其他用戶資料
  });
}
```

4. **遷移後的驗證**：

```javascript
async function verifyMigration() {
  const oldUsers = JSON.parse(fs.readFileSync('users.json', 'utf8'));
  const newUsers = await admin.auth().listUsers();
  
  console.log(`舊系統用戶數: ${oldUsers.length}`);
  console.log(`新系統用戶數: ${newUsers.users.length}`);
  
  // 驗證關鍵用戶資料
  for (const oldUser of oldUsers) {
    const newUser = newUsers.users.find(u => u.email === oldUser.email);
    if (newUser) {
      console.log(`用戶 ${oldUser.email} 遷移成功`);
    } else {
      console.log(`用戶 ${oldUser.email} 遷移失敗`);
    }
  }
}
```

5. **遷移後的用戶通知**：

```javascript
async function notifyUsers() {
  const users = await admin.auth().listUsers();
  
  for (const user of users.users) {
    try {
      await admin.auth().generateEmailVerificationLink(user.email);
      // 發送自定義郵件通知用戶系統已更新
      console.log(`已發送通知給用戶: ${user.email}`);
    } catch (error) {
      console.error(`發送通知給用戶 ${user.email} 時發生錯誤:`, error);
    }
  }
}
```

重要注意事項：

1. 在執行遷移之前，請務必備份所有用戶資料
2. 建議在非高峰時段進行遷移
3. 遷移完成後，保留舊系統一段時間，以便處理可能出現的問題
4. 確保新系統的 Firebase 配置（如 API 密鑰、域名等）已正確設置
5. 考慮設置一個過渡期，讓用戶有時間適應新系統

需要我為您詳細解釋任何步驟嗎？或者您需要幫助實現特定的遷移功能？
