# Telegram Mini App InitData Guide

A concise guide for properly using `initData` with the Telegram Mini Apps SDK (`@telegram-apps/sdk`).

## The Correct Initialization Order

```typescript
import { init, miniApp, initData, isTMA } from "@telegram-apps/sdk";

async function initializeTelegramApp() {
  // 1. Check if running in Telegram Mini App
  if (!(await isTMA())) {
    console.error("Not running in Telegram");
    return null;
  }

  // 2. Initialize the SDK
  init();

  // 3. Restore initData from storage
  initData.restore();

  // 4. Mount the miniApp component
  await miniApp.mount();

  // 5. Signal that the app is ready
  miniApp.ready();

  // 6. Access user data
  const user = initData.user();
  const chat = initData.chat();
  const startParam = initData.startParam();

  return user;
}
```

## Key Points

### ✅ DO

1. **Always check `isTMA()` first** - Prevents errors when running outside Telegram
2. **Call `initData.restore()`** - Retrieves launch parameters from storage
3. **Use `await miniApp.mount()`** - Wait for mount to complete
4. **Call methods without optional chaining** after `isTMA()` check:
   ```typescript
   const user = initData.user(); // ✅ Correct
   ```

### ❌ DON'T

1. **Don't use optional chaining unnecessarily**:

   ```typescript
   const user = initData.user?.(); // ❌ Unnecessary after isTMA check
   ```

2. **Don't skip `initData.restore()`** - Data won't be available:

   ```typescript
   init();
   const user = initData.user(); // ❌ Will be null!
   ```

3. **Don't forget to await `miniApp.mount()`**:

   ```typescript
   miniApp.mount(); // ❌ Missing await
   ```

4. **Don't wrap everything in try-catch** - Let errors surface:
   ```typescript
   try {
     initData.restore(); // ❌ Don't silence errors
   } catch {}
   ```

## React Example (useEffect)

```typescript
useEffect(() => {
  let mounted = true;

  const checkAccess = async () => {
    try {
      // Check if in Telegram
      if (!(await isTMA())) {
        setError("Please open from Telegram");
        return;
      }

      // Initialize SDK
      init();
      initData.restore();
      await miniApp.mount();
      miniApp.ready();

      // Get user data
      const user = initData.user();

      if (!user) {
        setError("Could not get user data");
        return;
      }

      // Use user data
      if (mounted) {
        setTelegramUser(user);
        console.log("User ID:", user.id);
        console.log("Username:", user.username);
      }
    } catch (error) {
      console.error("Initialization error:", error);
      if (mounted) {
        setError("Failed to initialize");
      }
    }
  };

  checkAccess();

  return () => {
    mounted = false;
  };
}, []);
```

## Available InitData Properties

```typescript
// User information
const user = initData.user();
// Returns: { id, first_name, last_name?, username?, language_code?, photo_url?, ... }

// Chat information (for apps opened in chats)
const chat = initData.chat();
// Returns: { id, type, title?, username?, photo_url? }

// Chat type
const chatType = initData.chatType();
// Returns: "sender" | "private" | "group" | "supergroup" | "channel"

// Chat instance
const chatInstance = initData.chatInstance();
// Returns: string

// Start parameter (from deep links)
const startParam = initData.startParam();
// Returns: string | undefined

// Raw init data string (for backend verification)
const raw = initData.raw();
// Returns: string
```

## Backend Verification

Send the raw initData to your backend for verification:

```typescript
// Frontend
const raw = initData.raw();
const response = await fetch("/api/verify", {
  headers: {
    Authorization: `tma ${raw}`,
  },
});
```

```python
# Backend (FastAPI example)
from fastapi import Header, HTTPException

async def verify_telegram_user(authorization: str = Header(None)):
    if not authorization or not authorization.startswith('tma '):
        raise HTTPException(401, "Invalid authorization")

    init_data = authorization[4:]  # Remove 'tma ' prefix
    # Verify init_data using Telegram's verification algorithm
    # (Check Telegram docs for HMAC-SHA256 verification)
```

## React.StrictMode Considerations

**Remove StrictMode for Telegram Mini Apps:**

```typescript
// ❌ DON'T use StrictMode with Telegram SDK
ReactDOM.createRoot(document.getElementById("root")!).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);

// ✅ DO render without StrictMode
ReactDOM.createRoot(document.getElementById("root")!).render(<App />);
```

**Why?** StrictMode causes components to mount twice in development, which triggers concurrent call errors with the Telegram SDK.

## Troubleshooting

### "User is null"

- ✅ Check you called `initData.restore()`
- ✅ Verify you're testing in actual Telegram (not browser)
- ✅ Check `isTMA()` returns true

### "ConcurrentCallError"

- ✅ Remove React.StrictMode
- ✅ Add cleanup in useEffect
- ✅ Use mounted flag for async state updates

### "MiniApp already mounting"

- ✅ Ensure you're not calling `mount()` multiple times
- ✅ Remove React.StrictMode
- ✅ Check you're not initializing in multiple places

## Testing Outside Telegram

For development, you can mock the data:

```typescript
if (import.meta.env.DEV && !(await isTMA())) {
  // Mock user for development
  const mockUser = {
    id: 123456789,
    first_name: "Test",
    username: "testuser",
  };
  setUser(mockUser);
}
```

## Complete Working Example

```typescript
import { useState, useEffect } from "react";
import { init, miniApp, initData, isTMA } from "@telegram-apps/sdk";

function App() {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState("");

  useEffect(() => {
    let mounted = true;

    async function initApp() {
      try {
        if (!(await isTMA())) {
          throw new Error("Not in Telegram");
        }

        init();
        initData.restore();
        await miniApp.mount();
        miniApp.ready();

        const telegramUser = initData.user();

        if (!telegramUser) {
          throw new Error("No user data");
        }

        if (mounted) {
          setUser(telegramUser);
          setLoading(false);
        }
      } catch (err) {
        console.error(err);
        if (mounted) {
          setError(err.message);
          setLoading(false);
        }
      }
    }

    initApp();

    return () => {
      mounted = false;
    };
  }, []);

  if (loading) return <div>Loading...</div>;
  if (error) return <div>Error: {error}</div>;

  return (
    <div>
      <h1>Hello, {user.first_name}!</h1>
      <p>Telegram ID: {user.id}</p>
    </div>
  );
}

export default App;
```

## Resources

- [Telegram Mini Apps Documentation](https://docs.telegram-mini-apps.com/)
- [@telegram-apps/sdk GitHub](https://github.com/Telegram-Mini-Apps/telegram-apps)
- [Telegram Bot API - Web Apps](https://core.telegram.org/bots/webapps)
