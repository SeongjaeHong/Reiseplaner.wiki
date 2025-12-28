# Do not try to use the cookie storage in the CSR app.
Link: [https://supabase.com/docs/guides/auth/sessions/pkce-flow](https://supabase.com/docs/guides/auth/sessions/pkce-flow)

If you don't use OAuth sign-in such as Google OAuth, you can use cookie storage.<br />
Otherwise, you should use only local storage.

If you try to sign-in with google OAuth when you use the cookie storage,<br />
you will get this error: `both auth code and code verifier should be non-empty`

This code below uses a cookie storage to keep the cookie only until the browser is closed, but it breaks OAuth sign-in.<br />
If you want users to be signed-out when the browser is closed, you should use other logics.<br />
Like, sign-out when the app is loaded.

```
// Keep the cookie until the browser is closed.
const cookieStorage = {
  getItem: (key: string) => {
    const value = document.cookie.split('; ').find((row) => row.startsWith(`${key}=`));
    return value ? decodeURIComponent(value.split('=')[1]) : null;
  },
  setItem: (key: string, value: string) => {
    document.cookie = `${key}=${encodeURIComponent(value)}; path=/; SameSite=Lax`;
  },
  removeItem: (key: string) => {
    document.cookie = `${key}=; expires=Thu, 01 Jan 1970 00:00:00 UTC; path=/;`;
  },
};

const supabaseUrl = import.meta.env.VITE_SUPABASE_URL as string;
const supabaseKey = import.meta.env.VITE_SUPABASE_KEY as string;
const supabase = createClient<Database>(supabaseUrl, supabaseKey, {
  auth: {
    storage: cookieStorage,  // PKCE uses only local storage. This line will break PKCE flow and causes OAuth sgin-in to fail.
    persistSession: true,
  },
});
```