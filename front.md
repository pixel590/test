# Структура проекта

```
frontend/
├── public
│   ├── favicon.svg
│   └── icons.svg
├── src
│   ├── assets
│   │   ├── hero.png
│   │   ├── react.svg
│   │   └── vite.svg
│   ├── components
│   │   ├── auth
│   │   │   └── auth-card-wrapper.tsx
│   │   ├── layout
│   │   │   ├── Header.tsx
│   │   │   └── MainLayout.tsx
│   │   ├── providers
│   │   │   └── notification-provider.tsx
│   │   ├── ui
│   │   │   ├── alert.tsx
│   │   │   ├── avatar.tsx
│   │   │   ├── button.tsx
│   │   │   ├── card.tsx
│   │   │   ├── dialog.tsx
│   │   │   ├── field.tsx
│   │   │   ├── input-otp.tsx
│   │   │   ├── input.tsx
│   │   │   ├── label.tsx
│   │   │   ├── separator.tsx
│   │   │   ├── sheet.tsx
│   │   │   ├── skeleton.tsx
│   │   │   └── tooltip.tsx
│   │   ├── app-sidebar.tsx
│   │   └── login-form.tsx
│   ├── features
│   │   ├── auth
│   │   │   ├── AuthGuards.tsx
│   │   │   ├── LoginPage.tsx
│   │   │   ├── RecoverPasswordPage.tsx
│   │   │   └── RegisterPage.tsx
│   │   └── profile
│   │       ├── pages
│   │       │   ├── security
│   │       │   │   ├── EmailSettings.tsx
│   │       │   │   ├── PasswordSettings.tsx
│   │       │   │   ├── PhoneSettings.tsx
│   │       │   │   ├── SecureDisableStep.tsx
│   │       │   │   └── TotpSettings.tsx
│   │       │   ├── EditProfilePage.tsx
│   │       │   ├── HistoryPage.tsx
│   │       │   ├── SecurityPage.tsx
│   │       │   └── SessionsPage.tsx
│   │       └── ProfileLayout.tsx
│   ├── hooks
│   │   └── use-mobile.ts
│   ├── lib
│   │   ├── error-parser.ts
│   │   └── utils.ts
│   ├── pages
│   │   └── HomePage.tsx
│   ├── api.ts
│   ├── App.css
│   ├── App.tsx
│   ├── index.css
│   ├── main.tsx
│   └── vite-env.d.ts
├── .gitignore
├── clear_all_and_run.bat
├── components.json
├── eslint.config.js
├── index.html
├── package.json
├── postcss.config.js
├── README.md
├── run-frontend.bat
├── tailwind.config.js
├── tsconfig.app.json
├── tsconfig.json
├── tsconfig.node.json
└── vite.config.ts
```

# Содержимое файлов

---

### `.gitignore`

```
# Logs
logs
*.log
npm-debug.log*
yarn-debug.log*
yarn-error.log*
pnpm-debug.log*
lerna-debug.log*

node_modules
dist
dist-ssr
*.local

# Editor directories and files
.vscode/*
!.vscode/extensions.json
.idea
.DS_Store
*.suo
*.ntvs*
*.njsproj
*.sln
*.sw?

doc_instructions_git_ignore.md

doc2.py
package-lock.json
```

---

### `clear_all_and_run.bat`

```batch
@echo off
:: Устанавливаем кодировку UTF-8
chcp 65001 >nul

:: --- БЛОК УДАЛЕНИЯ ---
set /p "ask_delete=Удалить node_modules, package-lock и очистить кэш? (y/n): "
if /i "%ask_delete%"=="y" (
    echo [1/4] Удаление временных файлов...
    if exist node_modules (
        rd /s /q node_modules
        echo   - node_modules удален.
    ) else (
        echo   - node_modules не найден.
    )

    if exist package-lock.json (
        del /f /q package-lock.json
        echo   - package-lock.json удален.
    )

    echo [2/4] Очистка кэша NPM...
    call npm cache clean --force
) else (
    echo Пропуск очистки.
)

:: --- БЛОК УСТАНОВКИ И ЗАПУСКА ---
echo.
set /p "ask_run=Установить зависимости и запустить сервер? (y/n): "
if /i "%ask_run%"=="y" (
    echo [3/4] Установка чистых зависимостей...
    call npm install
    if %ERRORLEVEL% NEQ 0 (
        echo [!] Произошла ошибка при установке зависимостей.
        pause
        exit /b
    )

    echo [4/4] Запуск проекта...
    echo Все операции успешно завершены!
    call npm run dev -- --force
) else (
    echo Завершение работы без запуска.
    pause
)

```

---

### `index.html`

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <link rel="icon" type="image/svg+xml" href="/favicon.svg" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>frontend</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.tsx"></script>
  </body>
</html>
```

---

### `package.json`

```json
{
  "name": "frontend",
  "private": true,
  "version": "0.1.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "lint": "eslint .",
    "preview": "vite preview"
  },
  "dependencies": {
    "@fontsource-variable/geist": "^5.1.0",
    "@radix-ui/react-avatar": "^1.1.1",
    "@radix-ui/react-dialog": "^1.1.15",
    "@radix-ui/react-label": "^2.1.8",
    "@radix-ui/react-separator": "^1.1.8",
    "@radix-ui/react-slot": "^1.2.4",
    "@radix-ui/react-tooltip": "^1.1.4",
    "axios": "^1.7.9",
    "class-variance-authority": "^0.7.1",
    "clsx": "^2.1.1",
    "framer-motion": "^12.0.0",
    "input-otp": "^1.4.1",
    "lucide-react": "^0.468.0",
    "qrcode.react": "^4.1.0",
    "react": "^19.0.0",
    "react-dom": "^19.0.0",
    "react-router-dom": "^6.28.0",
    "tailwind-merge": "^2.5.5",
    "tailwindcss-animate": "^1.0.7"
  },
  "devDependencies": {
    "@types/node": "^22.10.1",
    "@types/react": "^19.0.0",
    "@types/react-dom": "^19.0.0",
    "@vitejs/plugin-react": "^4.3.4",
    "autoprefixer": "^10.4.20",
    "eslint": "^9.16.0",
    "postcss": "^8.4.49",
    "tailwindcss": "^3.4.16",
    "typescript": "^5.7.2",
    "vite": "^6.0.3"
  }
}
```

---

### `src/App.css`

```css
.counter {
  font-size: 16px;
  padding: 5px 10px;
  border-radius: 5px;
  color: var(--accent);
  background: var(--accent-bg);
  border: 2px solid transparent;
  transition: border-color 0.3s;
  margin-bottom: 24px;

  &:hover {
    border-color: var(--accent-border);
  }
  &:focus-visible {
    outline: 2px solid var(--accent);
    outline-offset: 2px;
  }
}

.hero {
  position: relative;

  .base,
  .framework,
  .vite {
    inset-inline: 0;
    margin: 0 auto;
  }

  .base {
    width: 170px;
    position: relative;
    z-index: 0;
  }

  .framework,
  .vite {
    position: absolute;
  }

  .framework {
    z-index: 1;
    top: 34px;
    height: 28px;
    transform: perspective(2000px) rotateZ(300deg) rotateX(44deg) rotateY(39deg)
      scale(1.4);
  }

  .vite {
    z-index: 0;
    top: 107px;
    height: 26px;
    width: auto;
    transform: perspective(2000px) rotateZ(300deg) rotateX(40deg) rotateY(39deg)
      scale(0.8);
  }
}

#center {
  display: flex;
  flex-direction: column;
  gap: 25px;
  place-content: center;
  place-items: center;
  flex-grow: 1;

  @media (max-width: 1024px) {
    padding: 32px 20px 24px;
    gap: 18px;
  }
}

#next-steps {
  display: flex;
  border-top: 1px solid var(--border);
  text-align: left;

  & > div {
    flex: 1 1 0;
    padding: 32px;
    @media (max-width: 1024px) {
      padding: 24px 20px;
    }
  }

  .icon {
    margin-bottom: 16px;
    width: 22px;
    height: 22px;
  }

  @media (max-width: 1024px) {
    flex-direction: column;
    text-align: center;
  }
}

#docs {
  border-right: 1px solid var(--border);

  @media (max-width: 1024px) {
    border-right: none;
    border-bottom: 1px solid var(--border);
  }
}

#next-steps ul {
  list-style: none;
  padding: 0;
  display: flex;
  gap: 8px;
  margin: 32px 0 0;

  .logo {
    height: 18px;
  }

  a {
    color: var(--text-h);
    font-size: 16px;
    border-radius: 6px;
    background: var(--social-bg);
    display: flex;
    padding: 6px 12px;
    align-items: center;
    gap: 8px;
    text-decoration: none;
    transition: box-shadow 0.3s;

    &:hover {
      box-shadow: var(--shadow);
    }
    .button-icon {
      height: 18px;
      width: 18px;
    }
  }

  @media (max-width: 1024px) {
    margin-top: 20px;
    flex-wrap: wrap;
    justify-content: center;

    li {
      flex: 1 1 calc(50% - 8px);
    }

    a {
      width: 100%;
      justify-content: center;
      box-sizing: border-box;
    }
  }
}

#spacer {
  height: 88px;
  border-top: 1px solid var(--border);
  @media (max-width: 1024px) {
    height: 48px;
  }
}

.ticks {
  position: relative;
  width: 100%;

  &::before,
  &::after {
    content: "";
    position: absolute;
    top: -4.5px;
    border: 5px solid transparent;
  }

  &::before {
    left: 0;
    border-left-color: var(--border);
  }
  &::after {
    right: 0;
    border-right-color: var(--border);
  }
}
```

---

### `src/App.tsx`

```
import { BrowserRouter, Routes, Route, Navigate } from "react-router-dom";
import { NotificationProvider } from "./components/providers/notification-provider";
import { GuestRoute, PrivateRoute } from "./features/auth/AuthGuards";

import LoginPage from "./features/auth/LoginPage";
import RegisterPage from "./features/auth/RegisterPage";
import RecoverPasswordPage from "./features/auth/RecoverPasswordPage";
import HomePage from "./pages/HomePage";

// Layout & Profile
import MainLayout from "./components/layout/MainLayout";
import ProfileLayout from "./features/profile/ProfileLayout";
import EditProfilePage from "./features/profile/pages/EditProfilePage";
import SecurityPage from "./features/profile/pages/SecurityPage";
import SessionsPage from "./features/profile/pages/SessionsPage";
import HistoryPage from "./features/profile/pages/HistoryPage";

function App() {
  return (
    <NotificationProvider>
      <BrowserRouter>
        <Routes>
          <Route element={<GuestRoute />}>
            <Route path="/login" element={<LoginPage />} />
            <Route path="/register" element={<RegisterPage />} />
            <Route path="/password-restore" element={<RecoverPasswordPage />} />
          </Route>

          <Route element={<PrivateRoute />}>
            {/* Оборачиваем приватные страницы в MainLayout */}
            <Route element={<MainLayout />}>
              <Route path="/" element={<HomePage />} />

              {/* Личный кабинет */}
              <Route path="/profile" element={<ProfileLayout />}>
                <Route index element={<Navigate to="edit" replace />} />
                <Route path="edit" element={<EditProfilePage />} />
                <Route path="security" element={<SecurityPage />} />
                <Route path="sessions" element={<SessionsPage />} />
                <Route path="history" element={<HistoryPage />} />
              </Route>
            </Route>
          </Route>

          <Route path="*" element={<Navigate to="/" replace />} />
        </Routes>
      </BrowserRouter>
    </NotificationProvider>
  );
}

export default App;

```

---

### `src/api.ts`

```typescript
import axios from "axios";

// Используем переменную окружения из Vite
const API_URL = import.meta.env.VITE_API_URL || "http://localhost:8000";

export const apiClient = axios.create({
  baseURL: API_URL,
});

// Добавляем перехватчик для JWT токена
apiClient.interceptors.request.use((config) => {
  const token = localStorage.getItem("access_token");
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});
```

---

### `src/index.css`

```css
@import "@fontsource-variable/geist";

@tailwind base;
@tailwind components;
@tailwind utilities;

@layer base {
  :root {
    --background: oklch(1 0 0);
    --foreground: oklch(0.145 0 0);
    --card: oklch(1 0 0);
    --card-foreground: oklch(0.145 0 0);
    --popover: oklch(1 0 0);
    --popover-foreground: oklch(0.145 0 0);
    --primary: oklch(0.205 0 0);
    --primary-foreground: oklch(0.985 0 0);
    --secondary: oklch(0.97 0 0);
    --secondary-foreground: oklch(0.205 0 0);
    --muted: oklch(0.97 0 0);
    --muted-foreground: oklch(0.441 0 0);
    --accent: oklch(0.97 0 0);
    --accent-foreground: oklch(0.205 0 0);
    --destructive: oklch(0.577 0.245 27.325);
    --destructive-foreground: oklch(0.577 0.245 27.325);
    --border: oklch(0.922 0 0);
    --input: oklch(0.922 0 0);
    --ring: oklch(0.708 0 0);
    --chart-1: oklch(0.646 0.222 41.116);
    --chart-2: oklch(0.6 0.118 184.704);
    --chart-3: oklch(0.398 0.07 227.392);
    --chart-4: oklch(0.828 0.189 84.429);
    --chart-5: oklch(0.769 0.188 70.08);
    --radius: 0.5rem;
  }

  .dark {
    --background: oklch(0.145 0 0);
    --foreground: oklch(0.985 0 0);
    --card: oklch(0.145 0 0);
    --card-foreground: oklch(0.985 0 0);
    --popover: oklch(0.145 0 0);
    --popover-foreground: oklch(0.985 0 0);
    --primary: oklch(0.985 0 0);
    --primary-foreground: oklch(0.205 0 0);
    --secondary: oklch(0.269 0 0);
    --secondary-foreground: oklch(0.985 0 0);
    --muted: oklch(0.269 0 0);
    --muted-foreground: oklch(0.708 0 0);
    --accent: oklch(0.269 0 0);
    --accent-foreground: oklch(0.985 0 0);
    --destructive: oklch(0.396 0.141 25.723);
    --destructive-foreground: oklch(0.637 0.237 25.331);
    --border: oklch(0.269 0 0);
    --input: oklch(0.269 0 0);
    --ring: oklch(0.441 0 0);
    --chart-1: oklch(0.488 0.243 264.376);
    --chart-2: oklch(0.696 0.17 162.48);
    --chart-3: oklch(0.769 0.188 70.08);
    --chart-4: oklch(0.627 0.265 303.9);
    --chart-5: oklch(0.645 0.246 16.439);
  }
}

@layer base {
  * {
    @apply border-border;
  }
  body {
    @apply bg-background text-foreground;
  }
}

@layer utilities {
  .ui-glass-overlay {
    /* Затемняем фон: берем чистый черный и оставляем 60% непрозрачности */
    background-color: rgba(0, 0, 0, 0.6);
    backdrop-filter: blur(8px); /* Увеличили размытие для красоты */
    transition: all 0.3s ease-in-out;
  }

  .ui-glass-content {
    background-color: var(--background);
    backdrop-filter: blur(16px);
    border: 1px solid var(--border);
    box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.5);
    outline: none;
    /* Убираем любые стандартные обводки shadcn
    box-shadow: 0 0 0 1px var(--border); */
  }
}
```

---

### `src/main.tsx`

```
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import "./index.css";
import App from "./App.tsx";

createRoot(document.getElementById("root")!).render(
  <StrictMode>
    <App />
  </StrictMode>,
);

```

---

### `src/vite-env.d.ts`

```typescript
/// <reference types="vite/client" />
```

---

### `src/components/app-sidebar.tsx`

```
import { useEffect, useState } from "react";
import { Link, useLocation, useNavigate } from "react-router-dom";
import {
  Home,
  User,
  Shield,
  MonitorSmartphone,
  History,
  LogOut,
  ChevronUp,
  GalleryVerticalEnd,
} from "lucide-react";
import { motion, AnimatePresence } from "framer-motion";
import { apiClient } from "@/api";
import { Avatar, AvatarFallback, AvatarImage } from "@/components/ui/avatar";
import { Button } from "@/components/ui/button";
import { cn } from "@/lib/utils";
import {
  Sidebar,
  SidebarContent,
  SidebarGroup,
  SidebarGroupContent,
  SidebarMenu,
  SidebarMenuButton,
  SidebarMenuItem,
  SidebarFooter,
  SidebarHeader,
} from "@/components/ui/sidebar";

const menuItems = [
  { title: "Главная", url: "/", icon: Home },
  { title: "Настройки профиля", url: "/profile/edit", icon: User },
  { title: "Безопасность", url: "/profile/security", icon: Shield },
  {
    title: "Активные сессии",
    url: "/profile/sessions",
    icon: MonitorSmartphone,
  },
  { title: "История покупок", url: "/profile/history", icon: History },
];

export function AppSidebar() {
  const location = useLocation();
  const navigate = useNavigate();
  const [user, setUser] = useState<any>(null);
  const [showLogout, setShowLogout] = useState(false);

  useEffect(() => {
    apiClient
      .get("/user/me")
      .then((res) => setUser(res.data))
      .catch(() => {});
  }, []);

  const handleLogout = async () => {
    try {
      await apiClient.post("/auth/logout");
    } finally {
      localStorage.removeItem("access_token");
      navigate("/login");
    }
  };

  const backendUrl = import.meta.env.VITE_API_URL || "http://localhost:8000";
  const avatarSrc = user?.avatar_url
    ? user.avatar_url.startsWith("http")
      ? user.avatar_url
      : `${backendUrl}/media/${user.avatar_url}`
    : undefined;

  const initials = user
    ? `${user.first_name?.[0] || ""}${user.last_name?.[0] || ""}`.toUpperCase()
    : "";

  return (
    <Sidebar side="right" className="md:hidden border-l">
      {/* Шапка меню */}
      <SidebarHeader className="h-14 border-b flex justify-center px-4">
        <div className="flex items-center gap-3 font-bold text-lg tracking-tight h-full">
          <GalleryVerticalEnd className="size-5 text-primary" />
          <span>Навигация</span>
        </div>
      </SidebarHeader>

      {/* Основные пункты меню */}
      <SidebarContent className="p-3">
        <SidebarGroup>
          <SidebarGroupContent>
            <SidebarMenu className="gap-2">
              {menuItems.map((item) => (
                <SidebarMenuItem key={item.url}>
                  <SidebarMenuButton
                    asChild
                    isActive={
                      location.pathname === item.url ||
                      (item.url !== "/" &&
                        location.pathname.startsWith(item.url))
                    }
                    className="h-12 rounded-xl transition-all data-[active=true]:bg-primary/10 data-[active=true]:text-primary"
                  >
                    <Link
                      to={item.url}
                      className="flex items-center gap-4 px-3"
                    >
                      <item.icon
                        className={cn(
                          "size-5",
                          location.pathname === item.url
                            ? "text-primary"
                            : "text-muted-foreground",
                        )}
                      />
                      <span className="text-base font-medium">
                        {item.title}
                      </span>
                    </Link>
                  </SidebarMenuButton>
                </SidebarMenuItem>
              ))}
            </SidebarMenu>
          </SidebarGroupContent>
        </SidebarGroup>
      </SidebarContent>

      {/* Подвал меню: профиль и кнопка выйти */}
      <SidebarFooter className="p-4 border-t bg-muted/10">
        <div className="bg-background rounded-2xl p-2 border shadow-sm">
          <AnimatePresence>
            {showLogout && (
              <motion.div
                initial={{ height: 0, opacity: 0 }}
                animate={{ height: "auto", opacity: 1 }}
                exit={{ height: 0, opacity: 0 }}
                className="overflow-hidden"
              >
                <Button
                  variant="destructive"
                  className="w-full h-11 rounded-xl mb-2 gap-2 shadow-sm font-bold"
                  onClick={handleLogout}
                >
                  <LogOut className="size-4" /> Выйти
                </Button>
              </motion.div>
            )}
          </AnimatePresence>

          <button
            onClick={() => setShowLogout(!showLogout)}
            className="flex items-center gap-3 w-full p-2 rounded-xl hover:bg-muted transition-all active:scale-[0.98]"
          >
            <Avatar className="size-10 border shadow-sm">
              {avatarSrc && (
                <AvatarImage src={avatarSrc} className="object-cover" />
              )}
              <AvatarFallback className="bg-primary/5 text-primary text-xs font-bold">
                {initials || <User className="size-4" />}
              </AvatarFallback>
            </Avatar>
            <div className="flex flex-col flex-1 text-left min-w-0">
              <span className="font-bold text-sm truncate">
                {user ? `${user.first_name} ${user.last_name}` : "Загрузка..."}
              </span>
              <span className="text-[10px] text-muted-foreground truncate uppercase tracking-widest font-medium">
                {user?.email || "..."}
              </span>
            </div>
            <ChevronUp
              className={cn(
                "size-4 text-muted-foreground transition-transform",
                showLogout && "rotate-180",
              )}
            />
          </button>
        </div>
      </SidebarFooter>
    </Sidebar>
  );
}

```

---

### `src/components/login-form.tsx`

```
import { cn } from "@/lib/utils"
import { Button } from "@/components/ui/button"
import {
  Card,
  CardContent,
  CardDescription,
  CardHeader,
  CardTitle,
} from "@/components/ui/card"
import {
  Field,
  FieldDescription,
  FieldGroup,
  FieldLabel,
  FieldSeparator,
} from "@/components/ui/field"
import { Input } from "@/components/ui/input"

export function LoginForm({
  className,
  ...props
}: React.ComponentProps<"div">) {
  return (
    <div className={cn("flex flex-col gap-6", className)} {...props}>
      <Card>
        <CardHeader className="text-center">
          <CardTitle className="text-xl">Welcome back</CardTitle>
          <CardDescription>
            Login with your Apple or Google account
          </CardDescription>
        </CardHeader>
        <CardContent>
          <form>
            <FieldGroup>
              <Field>
                <Button variant="outline" type="button">
                  <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24">
                    <path
                      d="M12.152 6.896c-.948 0-2.415-1.078-3.96-1.04-2.04.027-3.91 1.183-4.961 3.014-2.117 3.675-.546 9.103 1.519 12.09 1.013 1.454 2.208 3.09 3.792 3.039 1.52-.065 2.09-.987 3.935-.987 1.831 0 2.35.987 3.96.948 1.637-.026 2.676-1.48 3.676-2.948 1.156-1.688 1.636-3.325 1.662-3.415-.039-.013-3.182-1.221-3.22-4.857-.026-3.04 2.48-4.494 2.597-4.559-1.429-2.09-3.623-2.324-4.39-2.376-2-.156-3.675 1.09-4.61 1.09zM15.53 3.83c.843-1.012 1.4-2.427 1.245-3.83-1.207.052-2.662.805-3.532 1.818-.78.896-1.454 2.338-1.273 3.714 1.338.104 2.715-.688 3.559-1.701"
                      fill="currentColor"
                    />
                  </svg>
                  Login with Apple
                </Button>
                <Button variant="outline" type="button">
                  <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24">
                    <path
                      d="M12.48 10.92v3.28h7.84c-.24 1.84-.853 3.187-1.787 4.133-1.147 1.147-2.933 2.4-6.053 2.4-4.827 0-8.6-3.893-8.6-8.72s3.773-8.72 8.6-8.72c2.6 0 4.507 1.027 5.907 2.347l2.307-2.307C18.747 1.44 16.133 0 12.48 0 5.867 0 .307 5.387.307 12s5.56 12 12.173 12c3.573 0 6.267-1.173 8.373-3.36 2.16-2.16 2.84-5.213 2.84-7.667 0-.76-.053-1.467-.173-2.053H12.48z"
                      fill="currentColor"
                    />
                  </svg>
                  Login with Google
                </Button>
              </Field>
              <FieldSeparator className="*:data-[slot=field-separator-content]:bg-card">
                Or continue with
              </FieldSeparator>
              <Field>
                <FieldLabel htmlFor="email">Email</FieldLabel>
                <Input
                  id="email"
                  type="email"
                  placeholder="m@example.com"
                  required
                />
              </Field>
              <Field>
                <div className="flex items-center">
                  <FieldLabel htmlFor="password">Password</FieldLabel>
                  <a
                    href="#"
                    className="ml-auto text-sm underline-offset-4 hover:underline"
                  >
                    Forgot your password?
                  </a>
                </div>
                <Input id="password" type="password" required />
              </Field>
              <Field>
                <Button type="submit">Login</Button>
                <FieldDescription className="text-center">
                  Don&apos;t have an account? <a href="#">Sign up</a>
                </FieldDescription>
              </Field>
            </FieldGroup>
          </form>
        </CardContent>
      </Card>
      <FieldDescription className="px-6 text-center">
        By clicking continue, you agree to our <a href="#">Terms of Service</a>{" "}
        and <a href="#">Privacy Policy</a>.
      </FieldDescription>
    </div>
  )
}

```

---

### `src/components/auth/auth-card-wrapper.tsx`

```
// src/components/auth/auth-card-wrapper.tsx
import { GalleryVerticalEnd } from "lucide-react";
import { FieldDescription } from "@/components/ui/field";

export function AuthCardWrapper({
  children,
  title,
  subtitle,
}: {
  children: React.ReactNode;
  title: string;
  subtitle?: React.ReactNode;
}) {
  return (
    <div className="flex min-h-svh flex-col items-center justify-center gap-6 bg-muted/20 p-6 md:p-10">
      <div className="flex w-full max-w-[350px] flex-col gap-6 animate-in fade-in zoom-in-95 duration-500">
        <div className="flex flex-col items-center gap-2 text-center">
          <div className="flex size-10 items-center justify-center rounded-md bg-primary text-primary-foreground shadow">
            <GalleryVerticalEnd className="size-6" />
          </div>
          <h1 className="text-2xl font-bold tracking-tight">{title}</h1>
          {subtitle && <FieldDescription>{subtitle}</FieldDescription>}
        </div>
        {children}
      </div>
    </div>
  );
}

```

---

### `src/components/layout/Header.tsx`

```
import { useEffect, useState } from "react";
import { useNavigate, Link, useLocation } from "react-router-dom";
import { LogOut, GalleryVerticalEnd, User, Menu, X } from "lucide-react";
import { Button } from "@/components/ui/button";
import { Avatar, AvatarFallback, AvatarImage } from "@/components/ui/avatar";
import { apiClient } from "@/api";
import { cn } from "@/lib/utils";

export function Header() {
  const navigate = useNavigate();
  const location = useLocation();
  const [user, setUser] = useState<any>(null);
  const [isMobileMenuOpen, setIsMobileMenuOpen] = useState(false);

  useEffect(() => {
    apiClient
      .get("/user/me")
      .then((res) => setUser(res.data))
      .catch(() => {});
  }, []);

  // Закрываем мобильное меню при переходе по ссылке
  useEffect(() => {
    setIsMobileMenuOpen(false);
  }, [location.pathname]);

  const handleLogout = async () => {
    try {
      await apiClient.post("/auth/logout");
    } finally {
      localStorage.removeItem("access_token");
      navigate("/login");
    }
  };

  const backendUrl = import.meta.env.VITE_API_URL || "http://localhost:8000";
  const avatarSrc = user?.avatar_url
    ? user.avatar_url.startsWith("http")
      ? user.avatar_url
      : `${backendUrl}/media/${user.avatar_url}`
    : undefined;

  const initials = user
    ? `${user.first_name?.[0] || ""}${user.last_name?.[0] || ""}`.toUpperCase()
    : "";

  const navLinks = [
    { name: "Главная", path: "/" },
    { name: "Мой профиль", path: "/profile" },
  ];

  return (
    <header className="sticky top-0 z-50 w-full border-b bg-background/95 backdrop-blur supports-[backdrop-filter]:bg-background/60 shadow-sm">
      <div className="flex h-16 w-full max-w-7xl mx-auto items-center justify-between px-4">
        {/* ЛОГОТИП */}
        <Link to="/" className="flex items-center gap-2 font-bold text-lg">
          <GalleryVerticalEnd className="size-6 text-primary" />
          <span className="tracking-tight">Cinema API</span>
        </Link>

        {/* НАВИГАЦИЯ И ПРОФИЛЬ ДЛЯ ПК */}
        <div className="hidden md:flex items-center gap-6">
          <nav className="flex items-center gap-6 text-sm font-medium">
            {navLinks.map((link) => (
              <Link
                key={link.path}
                to={link.path}
                className={cn(
                  "transition-colors hover:text-primary",
                  location.pathname === link.path ||
                    (link.path !== "/" &&
                      location.pathname.startsWith(link.path))
                    ? "text-primary"
                    : "text-muted-foreground",
                )}
              >
                {link.name}
              </Link>
            ))}
          </nav>

          <div className="h-6 w-px bg-border"></div>

          <div className="flex items-center gap-4">
            <div className="flex items-center gap-3">
              <span className="text-sm font-medium">
                {user ? user.first_name : "Загрузка..."}
              </span>
              <Avatar className="size-9 border shadow-sm">
                {avatarSrc && (
                  <AvatarImage src={avatarSrc} className="object-cover" />
                )}
                <AvatarFallback className="bg-primary/5 text-primary text-xs font-medium">
                  {initials || <User className="size-4" />}
                </AvatarFallback>
              </Avatar>
            </div>
            <Button
              variant="ghost"
              size="icon"
              onClick={handleLogout}
              className="text-muted-foreground hover:text-destructive"
            >
              <LogOut className="size-5" />
            </Button>
          </div>
        </div>

        {/* КНОПКА ГАМБУРГЕРА (МОБИЛКИ) */}
        <button
          className="md:hidden p-2 -mr-2 text-muted-foreground hover:text-foreground"
          onClick={() => setIsMobileMenuOpen(!isMobileMenuOpen)}
        >
          {isMobileMenuOpen ? (
            <X className="size-6" />
          ) : (
            <Menu className="size-6" />
          )}
        </button>
      </div>

      {/* ВЫПАДАЮЩЕЕ МЕНЮ ДЛЯ МОБИЛОК */}
      {isMobileMenuOpen && (
        <div className="md:hidden border-t bg-background px-4 py-4 space-y-4 shadow-lg animate-in slide-in-from-top-2">
          <nav className="flex flex-col gap-2">
            {navLinks.map((link) => (
              <Link
                key={link.path}
                to={link.path}
                className={cn(
                  "block px-4 py-3 rounded-xl text-base font-medium transition-colors",
                  location.pathname === link.path ||
                    (link.path !== "/" &&
                      location.pathname.startsWith(link.path))
                    ? "bg-primary/10 text-primary"
                    : "hover:bg-muted text-foreground",
                )}
              >
                {link.name}
              </Link>
            ))}
          </nav>
          <div className="pt-4 border-t flex items-center justify-between">
            <div className="flex items-center gap-3">
              <Avatar className="size-10 border shadow-sm">
                {avatarSrc && (
                  <AvatarImage src={avatarSrc} className="object-cover" />
                )}
                <AvatarFallback className="bg-primary/5 text-primary">
                  {initials || <User className="size-5" />}
                </AvatarFallback>
              </Avatar>
              <div className="flex flex-col">
                <span className="text-sm font-bold">
                  {user?.first_name} {user?.last_name}
                </span>
                <span className="text-xs text-muted-foreground">
                  {user?.email}
                </span>
              </div>
            </div>
            <Button
              variant="destructive"
              size="icon"
              onClick={handleLogout}
              className="rounded-xl"
            >
              <LogOut className="size-4" />
            </Button>
          </div>
        </div>
      )}
    </header>
  );
}

```

---

### `src/components/layout/MainLayout.tsx`

```
import { Outlet } from "react-router-dom";
import { Header } from "./Header";

export default function MainLayout() {
  return (
    <div className="min-h-screen flex flex-col bg-muted/10">
      <Header />
      <main className="flex-1 w-full max-w-7xl mx-auto">
        <Outlet />
      </main>
    </div>
  );
}

```

---

### `src/components/providers/notification-provider.tsx`

```
// src/components/providers/notification-provider.tsx
import React, {
  createContext,
  useContext,
  useState,
  useCallback,
  useEffect,
  useRef,
} from "react";
import { Alert, AlertTitle, AlertDescription } from "@/components/ui/alert";
import { AlertCircle, CheckCircle2, Info, X } from "lucide-react";
import { cn } from "@/lib/utils";

type NotificationType = "default" | "destructive" | "success";

interface Notification {
  id: string;
  type: NotificationType;
  title: string;
  description?: string;
}

interface NotificationContextType {
  showNotification: (n: Omit<Notification, "id">) => void;
}

const NotificationContext = createContext<NotificationContextType | undefined>(
  undefined,
);

const NotificationItem = ({
  notification,
  onClose,
}: {
  notification: Notification;
  onClose: (id: string) => void;
}) => {
  const [isVisible, setIsVisible] = useState(true);
  const timerRef = useRef<ReturnType<typeof setTimeout> | null>(null);

  const startTimer = useCallback(() => {
    timerRef.current = setTimeout(() => {
      setIsVisible(false);
      setTimeout(() => onClose(notification.id), 300);
    }, 3000);
  }, [notification.id, onClose]);

  const clearTimer = useCallback(() => {
    if (timerRef.current) clearTimeout(timerRef.current);
  }, []);

  useEffect(() => {
    startTimer();
    return () => clearTimer();
  }, [startTimer, clearTimer]);

  return (
    <div
      onMouseEnter={clearTimer}
      onMouseLeave={startTimer}
      className={cn(
        "pointer-events-auto w-full transition-all duration-300",
        isVisible
          ? "animate-in fade-in slide-in-from-right-8"
          : "animate-out fade-out slide-out-to-right-8",
      )}
    >
      <Alert
        variant={
          notification.type === "destructive" ? "destructive" : "default"
        }
        className="relative bg-background/95 backdrop-blur shadow-lg"
      >
        {notification.type === "destructive" && (
          <AlertCircle className="h-4 w-4" />
        )}
        {notification.type === "success" && (
          <CheckCircle2 className="h-4 w-4 text-green-600" />
        )}
        {notification.type === "default" && (
          <Info className="h-4 w-4 text-blue-600" />
        )}

        <AlertTitle>{notification.title}</AlertTitle>
        {notification.description && (
          <AlertDescription>{notification.description}</AlertDescription>
        )}

        <button
          onClick={() => {
            setIsVisible(false);
            setTimeout(() => onClose(notification.id), 300);
          }}
          className="absolute right-2 top-2 opacity-50 hover:opacity-100 transition-opacity"
        >
          <X className="h-4 w-4" />
        </button>
      </Alert>
    </div>
  );
};

export const NotificationProvider = ({
  children,
}: {
  children: React.ReactNode;
}) => {
  const [notifications, setNotifications] = useState<Notification[]>([]);

  const showNotification = useCallback((n: Omit<Notification, "id">) => {
    const id = Math.random().toString(36).substring(2, 9);
    setNotifications((prev) => [...prev, { ...n, id }]);
  }, []);

  return (
    <NotificationContext.Provider value={{ showNotification }}>
      {children}
      <div className="fixed bottom-6 right-6 z-[100] w-full max-w-[380px] flex flex-col gap-3 pointer-events-none">
        {notifications.map((n) => (
          <NotificationItem
            key={n.id}
            notification={n}
            onClose={(id) =>
              setNotifications((p) => p.filter((x) => x.id !== id))
            }
          />
        ))}
      </div>
    </NotificationContext.Provider>
  );
};

export const useNotifications = () => {
  const ctx = useContext(NotificationContext);
  if (!ctx)
    throw new Error(
      "useNotifications must be used within NotificationProvider",
    );
  return ctx;
};

```

---

### `src/features/auth/AuthGuards.tsx`

```
// src/features/auth/AuthGuard.tsx
import { Navigate, Outlet } from "react-router-dom";

export const GuestRoute = () => {
  const token = localStorage.getItem("access_token");
  // Если авторизован, не пускаем на /login, редирект на главную
  return token ? <Navigate to="/" replace /> : <Outlet />;
};

export const PrivateRoute = () => {
  const token = localStorage.getItem("access_token");
  // Если НЕ авторизован, выкидываем на /login
  return token ? <Outlet /> : <Navigate to="/login" replace />;
};

```

---

### `src/features/auth/LoginPage.tsx`

```
import { useState, useEffect } from "react";
import { Link } from "react-router-dom";
import { motion, AnimatePresence } from "framer-motion";
import { apiClient } from "@/api";
import { parseError } from "@/lib/error-parser";
import { useNotifications } from "@/components/providers/notification-provider";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Field, FieldLabel } from "@/components/ui/field";
import { AuthCardWrapper } from "@/components/auth/auth-card-wrapper";
import {
  InputOTP,
  InputOTPGroup,
  InputOTPSlot,
} from "@/components/ui/input-otp";
import {
  Loader2,
  ArrowRight,
  ChevronLeft,
  Smartphone,
  ShieldCheck,
} from "lucide-react";
import { cn } from "@/lib/utils";

type Step = "credentials" | "email_code" | "mfa_choice" | "totp" | "phone";

export default function LoginPage() {
  const { showNotification } = useNotifications();
  const [step, setStep] = useState<Step>("credentials");
  const [loading, setLoading] = useState(false);
  const [isSuccess, setIsSuccess] = useState(false);
  const [isError, setIsError] = useState(false);
  const [form, setForm] = useState({ email: "", password: "" });
  const [code, setCode] = useState("");
  const [mfaData, setMfaData] = useState<{ methods: string[]; phone?: string }>(
    { methods: [] },
  );

  useEffect(() => {
    const target = step === "phone" ? 4 : 6;
    if (code.length === target && !loading && !isSuccess) onVerify();
  }, [code]);

  const processResponse = (data: any) => {
    if (data.access_token) {
      setIsSuccess(true);
      localStorage.setItem("access_token", data.access_token);
      setTimeout(() => {
        window.location.href = "/";
      }, 900);
      return;
    }

    setLoading(false);
    // ПЕРЕХОД К ВВОДУ КОДА ПОСЛЕ ЗАПРОСА ЗВОНКА
    if (data.detail && data.detail.toLowerCase().includes("звонок")) {
      setStep("phone");
      setCode("");
      showNotification({
        type: "success",
        title: "Ожидайте",
        description: data.detail,
      });
      return;
    }

    if (data.email_mask) {
      setStep("email_code");
      setCode("");
      showNotification({
        type: "default",
        title: "Защита",
        description: `Код на ${data.email_mask}`,
      });
    } else if (data.available_methods) {
      setMfaData({ methods: data.available_methods, phone: data.phone_mask });
      setStep("mfa_choice");
    }
  };

  const executeCall = async (apiCall: () => Promise<any>) => {
    setLoading(true);
    setIsError(false);
    try {
      const res = await apiCall();
      processResponse(res.data);
    } catch (err: any) {
      setIsError(true);
      setLoading(false);
      showNotification({
        type: "destructive",
        title: "Ошибка",
        description: parseError(err),
      });
      setTimeout(() => setIsError(false), 800);
    }
  };

  const onVerify = () => {
    if (loading || isSuccess) return;
    const p = { email: form.email, code };
    if (step === "email_code")
      executeCall(() => apiClient.post("/auth/login/2fa_email", p));
    else if (step === "totp")
      executeCall(() => apiClient.post("/auth/login/totp", p));
    else if (step === "phone")
      executeCall(() => apiClient.post("/auth/phone/login/confirm", p));
  };

  return (
    <AuthCardWrapper
      title={isSuccess ? "Вход..." : "С возвращением"}
      subtitle={
        step === "credentials" ? (
          <p>
            Нет аккаунта?{" "}
            <Link to="/register" className="underline">
              Создать
            </Link>
          </p>
        ) : (
          "Безопасность"
        )
      }
    >
      <div className="grid gap-6">
        <AnimatePresence mode="wait">
          {step === "credentials" && (
            <motion.form
              key="c"
              initial={{ opacity: 0 }}
              animate={{ opacity: 1 }}
              exit={{ opacity: 0 }}
              onSubmit={(e) => {
                e.preventDefault();
                executeCall(() =>
                  apiClient.post("/auth/login", {
                    ...form,
                    captcha_token: "1",
                  }),
                );
              }}
              className="grid gap-4"
            >
              <Field>
                <FieldLabel>Email</FieldLabel>
                <Input
                  type="email"
                  required
                  value={form.email}
                  onChange={(e) => setForm({ ...form, email: e.target.value })}
                />
              </Field>
              <Field>
                <div className="flex justify-between items-center">
                  <FieldLabel>Пароль</FieldLabel>
                  <Link
                    to="/password-restore"
                    className="text-xs opacity-50 underline"
                  >
                    Забыли?
                  </Link>
                </div>
                <Input
                  type="password"
                  required
                  value={form.password}
                  onChange={(e) =>
                    setForm({ ...form, password: e.target.value })
                  }
                />
              </Field>
              <Button disabled={loading} className="relative h-10 mt-2">
                <AnimatePresence mode="wait">
                  {loading ? (
                    <motion.div
                      key="l"
                      className="absolute inset-0 flex items-center justify-center"
                    >
                      <Loader2 className="animate-spin size-5" />
                    </motion.div>
                  ) : (
                    <span key="t">Войти</span>
                  )}
                </AnimatePresence>
              </Button>
            </motion.form>
          )}

          {(step === "email_code" || step === "totp" || step === "phone") && (
            <motion.div
              key="o"
              initial={{ opacity: 0, scale: 0.95 }}
              animate={{ opacity: 1, scale: 1 }}
              className="flex flex-col items-center gap-6"
            >
              <div className="text-center">
                <p className="text-sm font-bold">
                  {step === "phone" ? "Входящий звонок" : "Код проверки"}
                </p>
                <p className="text-[11px] text-muted-foreground mt-1">
                  {step === "email_code" && "Мы отправили код на вашу почту"}
                  {step === "totp" && "Введите код из Google Authenticator"}
                  {step === "phone" &&
                    `Введите последние 4 цифры номера входящего звонка`}
                </p>
              </div>
              <InputOTP
                maxLength={step === "phone" ? 4 : 6}
                value={code}
                onChange={(v) => {
                  setCode(v.replace(/\D/g, ""));
                  setIsError(false);
                }}
                disabled={loading || isSuccess}
                inputMode="numeric"
                autoFocus
              >
                <InputOTPGroup>
                  {[...Array(step === "phone" ? 4 : 6)].map((_, i) => (
                    <InputOTPSlot
                      key={i}
                      index={i}
                      isSuccess={isSuccess}
                      isError={isError}
                    />
                  ))}
                </InputOTPGroup>
              </InputOTP>
              <div className="flex flex-col w-full gap-3">
                <Button
                  className="w-full h-12 text-base relative overflow-hidden"
                  disabled={
                    loading ||
                    code.length < (step === "phone" ? 4 : 6) ||
                    isSuccess
                  }
                  onClick={onVerify}
                >
                  <AnimatePresence mode="wait">
                    {loading || isSuccess ? (
                      <motion.div
                        key="l"
                        initial={{ opacity: 0 }}
                        animate={{ opacity: 1 }}
                        className="absolute inset-0 flex items-center justify-center"
                      >
                        <Loader2
                          className={cn(
                            "animate-spin size-6",
                            isSuccess && "text-emerald-500",
                          )}
                        />
                      </motion.div>
                    ) : (
                      <span className="flex items-center gap-2">
                        Подтвердить <ArrowRight className="size-4" />
                      </span>
                    )}
                  </AnimatePresence>
                </Button>
                {!isSuccess && (
                  <Button
                    variant="ghost"
                    size="sm"
                    onClick={() =>
                      step === "email_code"
                        ? setStep("credentials")
                        : setStep("mfa_choice")
                    }
                    className="text-xs opacity-40"
                  >
                    <ChevronLeft className="size-3 mr-1" /> Назад
                  </Button>
                )}
              </div>
            </motion.div>
          )}

          {step === "mfa_choice" && (
            <motion.div
              key="m"
              initial={{ opacity: 0, y: 10 }}
              animate={{ opacity: 1, y: 0 }}
              exit={{ opacity: 0 }}
              className="flex flex-col gap-3"
            >
              <p className="text-xs text-center text-muted-foreground mb-2">
                Выберите способ подтверждения
              </p>

              {mfaData.methods.includes("totp") && (
                <button
                  onClick={() => {
                    setStep("totp");
                    setCode("");
                  }}
                  className="flex items-center gap-4 p-4 rounded-xl border-2 border-transparent bg-muted/50 hover:bg-muted hover:border-primary/20 transition-all text-left group"
                >
                  <div className="size-10 rounded-lg bg-primary/10 flex items-center justify-center text-primary group-hover:scale-110 transition-transform">
                    <ShieldCheck className="size-6" />
                  </div>
                  <div className="flex-1">
                    <p className="text-sm font-bold">Приложение</p>
                    <p className="text-[11px] opacity-60">
                      Google Authenticator
                    </p>
                  </div>
                  <ArrowRight className="size-4 opacity-0 group-hover:opacity-100 -translate-x-2 group-hover:translate-x-0 transition-all" />
                </button>
              )}

              {mfaData.methods.includes("phone") && (
                <button
                  disabled={loading}
                  onClick={() =>
                    executeCall(() =>
                      apiClient.post("/auth/phone/login/request", {
                        email: form.email,
                      }),
                    )
                  }
                  className="flex items-center gap-4 p-4 rounded-xl border-2 border-transparent bg-muted/50 hover:bg-muted hover:border-primary/20 transition-all text-left group disabled:opacity-50"
                >
                  <div className="size-10 rounded-lg bg-primary/10 flex items-center justify-center text-primary group-hover:scale-110 transition-transform">
                    {loading ? (
                      <Loader2 className="animate-spin size-5" />
                    ) : (
                      <Smartphone className="size-6" />
                    )}
                  </div>
                  <div className="flex-1">
                    <p className="text-sm font-bold">Звонок</p>
                    <p className="text-[11px] opacity-60">
                      Код в номере телефона
                    </p>
                  </div>
                  <ArrowRight className="size-4 opacity-0 group-hover:opacity-100 -translate-x-2 group-hover:translate-x-0 transition-all" />
                </button>
              )}

              <Button
                variant="ghost"
                size="sm"
                onClick={() => setStep("credentials")}
                className="text-xs opacity-40 mt-2"
              >
                <ChevronLeft className="size-3 mr-1" /> К вводу пароля
              </Button>
            </motion.div>
          )}
        </AnimatePresence>
      </div>
    </AuthCardWrapper>
  );
}

```

---

### `src/features/auth/RecoverPasswordPage.tsx`

```
import { useState, useEffect } from "react";
import { useNavigate, Link } from "react-router-dom";
import { motion, AnimatePresence } from "framer-motion";
import { apiClient } from "@/api";
import { parseError } from "@/lib/error-parser";
import { useNotifications } from "@/components/providers/notification-provider";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Field, FieldLabel } from "@/components/ui/field";
import { AuthCardWrapper } from "@/components/auth/auth-card-wrapper";
import {
  InputOTP,
  InputOTPGroup,
  InputOTPSlot,
} from "@/components/ui/input-otp";
import { Loader2, ChevronLeft, ArrowRight } from "lucide-react";
import { cn } from "@/lib/utils";

export default function RecoverPasswordPage() {
  const navigate = useNavigate();
  const { showNotification } = useNotifications();
  const [step, setStep] = useState<
    "email" | "email_code" | "phone_code" | "new_password"
  >("email");
  const [loading, setLoading] = useState(false);
  const [isSuccess, setIsSuccess] = useState(false);
  const [isError, setIsError] = useState(false);
  const [form, setForm] = useState({
    email: "",
    emailCode: "",
    phoneCode: "",
    newPassword: "",
  });

  useEffect(() => {
    if (step === "email_code" && form.emailCode.length === 6)
      setStep("new_password");
    if (step === "phone_code" && form.phoneCode.length === 4 && !loading)
      submitReset();
  }, [form.emailCode, form.phoneCode]);

  const execute = async (apiCall: () => Promise<any>, next: typeof step) => {
    setLoading(true);
    setIsError(false);
    try {
      await apiCall();
      setStep(next);
    } catch (err: any) {
      setIsError(true);
      showNotification({
        type: "destructive",
        title: "Ошибка",
        description: parseError(err),
      });
      setTimeout(() => setIsError(false), 800);
    } finally {
      setLoading(false);
    }
  };

  const submitReset = async () => {
    if (loading || isSuccess) return;
    setLoading(true);
    setIsError(false);
    try {
      const res = await apiClient.post("/auth/password/reset", {
        email: form.email,
        code: form.emailCode,
        phone_code: form.phoneCode,
        new_password: form.newPassword,
      });
      setIsSuccess(true);
      showNotification({
        type: "success",
        title: "Успешно",
        description: res.data.detail,
      });
      setTimeout(() => navigate("/login"), 1200);
    } catch (err: any) {
      if (err.response?.data?.detail?.includes("телефон")) {
        await apiClient.post("/auth/password/reset/phone-request", {
          email: form.email,
          code: form.emailCode,
        });
        setStep("phone_code");
      } else {
        setIsError(true);
        showNotification({
          type: "destructive",
          title: "Ошибка",
          description: parseError(err),
        });
        setTimeout(() => setIsError(false), 800);
      }
    } finally {
      setLoading(false);
    }
  };

  return (
    <AuthCardWrapper
      title={isSuccess ? "Обновление..." : "Сброс пароля"}
      subtitle={
        <Link to="/login" className="underline">
          Вспомнили пароль?
        </Link>
      }
    >
      <div className="grid gap-6">
        <AnimatePresence mode="wait">
          {step === "email" && (
            <motion.form
              key="e"
              initial={{ opacity: 0 }}
              animate={{ opacity: 1 }}
              exit={{ opacity: 0 }}
              onSubmit={(e) => {
                e.preventDefault();
                execute(
                  () =>
                    apiClient.post("/auth/password/forgot", {
                      email: form.email,
                      captcha_token: "1",
                    }),
                  "email_code",
                );
              }}
              className="grid gap-4"
            >
              <Field>
                <FieldLabel>Email</FieldLabel>
                <Input
                  type="email"
                  required
                  value={form.email}
                  onChange={(e) => setForm({ ...form, email: e.target.value })}
                />
              </Field>
              <Button disabled={loading} className="relative h-10 mt-2">
                {loading ? (
                  <Loader2 className="animate-spin size-5" />
                ) : (
                  "Отправить код"
                )}
              </Button>
            </motion.form>
          )}

          {(step === "email_code" || step === "phone_code") && (
            <motion.div
              key="c"
              initial={{ opacity: 0, y: 10 }}
              animate={{ opacity: 1, y: 0 }}
              className="flex flex-col items-center gap-6"
            >
              <p className="text-[11px] text-center text-muted-foreground">
                {step === "email_code"
                  ? "Введите 6 цифр из письма"
                  : "Введите 4 цифры из звонка"}
              </p>
              <InputOTP
                maxLength={step === "email_code" ? 6 : 4}
                value={step === "email_code" ? form.emailCode : form.phoneCode}
                onChange={(v) => {
                  setForm({
                    ...form,
                    [step === "email_code" ? "emailCode" : "phoneCode"]:
                      v.replace(/\D/g, ""),
                  });
                  setIsError(false);
                }}
                disabled={loading}
                autoFocus
              >
                <InputOTPGroup>
                  {[...Array(step === "email_code" ? 6 : 4)].map((_, i) => (
                    <InputOTPSlot
                      key={i}
                      index={i}
                      isError={isError}
                      isSuccess={
                        step === "email_code" && form.emailCode.length === 6
                      }
                    />
                  ))}
                </InputOTPGroup>
              </InputOTP>
              <Button
                variant="ghost"
                size="sm"
                onClick={() => setStep("email")}
                className="text-xs opacity-40"
              >
                <ChevronLeft className="size-3 mr-1" /> Назад к Email
              </Button>
            </motion.div>
          )}

          {step === "new_password" && (
            <motion.form
              key="p"
              initial={{ opacity: 0 }}
              animate={{ opacity: 1 }}
              onSubmit={(e) => {
                e.preventDefault();
                submitReset();
              }}
              className="grid gap-4"
            >
              <Field>
                <FieldLabel>Придумайте новый пароль</FieldLabel>
                <Input
                  type="password"
                  required
                  value={form.newPassword}
                  onChange={(e) =>
                    setForm({ ...form, newPassword: e.target.value })
                  }
                />
              </Field>
              <Button
                disabled={loading || isSuccess}
                className="relative h-12 overflow-hidden"
              >
                <AnimatePresence mode="wait">
                  {loading || isSuccess ? (
                    <motion.div
                      key="l"
                      className="absolute inset-0 flex items-center justify-center"
                    >
                      <Loader2
                        className={cn(
                          "animate-spin size-6",
                          isSuccess && "text-emerald-500",
                        )}
                      />
                    </motion.div>
                  ) : (
                    <span className="flex items-center gap-2">
                      Сбросить пароль <ArrowRight className="size-4" />
                    </span>
                  )}
                </AnimatePresence>
              </Button>
            </motion.form>
          )}
        </AnimatePresence>
      </div>
    </AuthCardWrapper>
  );
}

```

---

### `src/features/auth/RegisterPage.tsx`

```
import { useState, useEffect } from "react";
import { Link } from "react-router-dom";
import { motion, AnimatePresence } from "framer-motion";
import { apiClient } from "@/api";
import { parseError } from "@/lib/error-parser";
import { useNotifications } from "@/components/providers/notification-provider";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Field, FieldLabel } from "@/components/ui/field";
import { AuthCardWrapper } from "@/components/auth/auth-card-wrapper";
import {
  InputOTP,
  InputOTPGroup,
  InputOTPSlot,
} from "@/components/ui/input-otp";
import { Loader2, ChevronLeft, ArrowRight } from "lucide-react";
import { cn } from "@/lib/utils";

export default function RegisterPage() {
  const { showNotification } = useNotifications();
  const [step, setStep] = useState<"details" | "verify">("details");
  const [loading, setLoading] = useState(false);
  const [isSuccess, setIsSuccess] = useState(false);
  const [isError, setIsError] = useState(false);
  const [form, setForm] = useState({
    firstName: "",
    lastName: "",
    email: "",
    password: "",
  });
  const [code, setCode] = useState("");

  useEffect(() => {
    if (code.length === 6 && step === "verify" && !loading && !isSuccess) {
      handleConfirm();
    }
  }, [code]);

  const handleRegister = async (e: React.FormEvent) => {
    e.preventDefault();
    setLoading(true);
    try {
      await apiClient.post("/auth/register", {
        first_name: form.firstName,
        last_name: form.lastName,
        email: form.email,
        password: form.password,
        captcha_token: "1",
      });
      setStep("verify");
      showNotification({
        type: "success",
        title: "Код отправлен",
        description: form.email,
      });
    } catch (err) {
      showNotification({
        type: "destructive",
        title: "Ошибка",
        description: parseError(err),
      });
    } finally {
      setLoading(false);
    }
  };

  const handleConfirm = async () => {
    if (loading || isSuccess) return;
    setLoading(true);
    setIsError(false);
    try {
      const res = await apiClient.post("/auth/register/confirm", {
        email: form.email,
        code,
      });
      setIsSuccess(true);
      localStorage.setItem("access_token", res.data.access_token);
      setTimeout(() => {
        window.location.href = "/";
      }, 900);
    } catch (err) {
      setIsError(true);
      showNotification({
        type: "destructive",
        title: "Ошибка",
        description: parseError(err),
      });
      setTimeout(() => setIsError(false), 800);
    } finally {
      setLoading(false);
    }
  };

  return (
    <AuthCardWrapper
      title={isSuccess ? "Вход..." : "Создать аккаунт"}
      subtitle={
        step === "details" ? (
          <p>
            Есть аккаунт?{" "}
            <Link to="/login" className="underline">
              Войти
            </Link>
          </p>
        ) : (
          `Код подтверждения на ${form.email}`
        )
      }
    >
      <div className="grid gap-6">
        <AnimatePresence mode="wait">
          {step === "details" ? (
            <motion.form
              key="d"
              initial={{ opacity: 0 }}
              animate={{ opacity: 1 }}
              exit={{ opacity: 0 }}
              onSubmit={handleRegister}
              className="grid gap-4"
            >
              <div className="grid grid-cols-2 gap-4">
                <Field>
                  <FieldLabel>Имя</FieldLabel>
                  <Input
                    required
                    value={form.firstName}
                    onChange={(e) =>
                      setForm({ ...form, firstName: e.target.value })
                    }
                  />
                </Field>
                <Field>
                  <FieldLabel>Фамилия</FieldLabel>
                  <Input
                    required
                    value={form.lastName}
                    onChange={(e) =>
                      setForm({ ...form, lastName: e.target.value })
                    }
                  />
                </Field>
              </div>
              <Field>
                <FieldLabel>Email</FieldLabel>
                <Input
                  type="email"
                  required
                  value={form.email}
                  onChange={(e) => setForm({ ...form, email: e.target.value })}
                />
              </Field>
              <Field>
                <FieldLabel>Пароль</FieldLabel>
                <Input
                  type="password"
                  required
                  value={form.password}
                  onChange={(e) =>
                    setForm({ ...form, password: e.target.value })
                  }
                />
              </Field>
              <Button
                disabled={loading}
                className="relative h-10 overflow-hidden mt-2"
              >
                <AnimatePresence mode="wait">
                  {loading ? (
                    <motion.div
                      key="l"
                      className="absolute inset-0 flex items-center justify-center"
                    >
                      <Loader2 className="animate-spin size-5" />
                    </motion.div>
                  ) : (
                    <span key="t">Зарегистрироваться</span>
                  )}
                </AnimatePresence>
              </Button>
            </motion.form>
          ) : (
            <motion.div
              key="v"
              initial={{ opacity: 0, y: 10 }}
              animate={{ opacity: 1, y: 0 }}
              className="flex flex-col items-center gap-6"
            >
              <InputOTP
                maxLength={6}
                value={code}
                onChange={(v) => {
                  setCode(v.replace(/\D/g, ""));
                  setIsError(false);
                }}
                disabled={loading || isSuccess}
                autoFocus
              >
                <InputOTPGroup>
                  {[...Array(6)].map((_, i) => (
                    <InputOTPSlot
                      key={i}
                      index={i}
                      isSuccess={isSuccess}
                      isError={isError}
                    />
                  ))}
                </InputOTPGroup>
              </InputOTP>
              <div className="flex flex-col w-full gap-3">
                <Button
                  className="w-full h-12 text-base relative overflow-hidden"
                  onClick={handleConfirm}
                  disabled={loading || code.length < 6 || isSuccess}
                >
                  <AnimatePresence mode="wait">
                    {loading || isSuccess ? (
                      <motion.div
                        key="l"
                        initial={{ opacity: 0 }}
                        animate={{ opacity: 1 }}
                        className="absolute inset-0 flex items-center justify-center"
                      >
                        <Loader2
                          className={cn(
                            "animate-spin size-6",
                            isSuccess && "text-emerald-500",
                          )}
                        />
                      </motion.div>
                    ) : (
                      <span className="flex items-center gap-2">
                        Завершить <ArrowRight className="size-4" />
                      </span>
                    )}
                  </AnimatePresence>
                </Button>
                {!isSuccess && (
                  <Button
                    variant="ghost"
                    size="sm"
                    onClick={() => setStep("details")}
                    className="text-xs opacity-40"
                  >
                    <ChevronLeft className="size-3 mr-1" /> Назад
                  </Button>
                )}
              </div>
            </motion.div>
          )}
        </AnimatePresence>
      </div>
    </AuthCardWrapper>
  );
}

```

---

### `src/features/profile/ProfileLayout.tsx`

```
import { useEffect, useState } from "react";
import { Outlet, NavLink, useOutletContext } from "react-router-dom";
import { apiClient } from "@/api";
import { useNotifications } from "@/components/providers/notification-provider";
import {
  User,
  Shield,
  MonitorSmartphone,
  History,
  Loader2,
  Camera,
  Trash2,
} from "lucide-react";
import { cn } from "@/lib/utils";

export type UserProfile = {
  id: number;
  email: string;
  first_name: string;
  last_name: string;
  phone: string | null;
  role_name: string;
  status: string;
  avatar_url: string | null;
  is_totp_enabled: boolean;
  is_phone_2fa_enabled: boolean;
  is_email_2fa_enabled: boolean;
};

export function useProfile() {
  return useOutletContext<{
    user: UserProfile;
    refreshUser: () => Promise<void>;
  }>();
}

export default function ProfileLayout() {
  const { showNotification } = useNotifications();
  const [user, setUser] = useState<UserProfile | null>(null);
  const [loading, setLoading] = useState(true);

  const fetchUser = async () => {
    try {
      const res = await apiClient.get("/user/me");
      setUser(res.data);
    } catch (error) {
      showNotification({
        type: "destructive",
        title: "Ошибка",
        description: "Не удалось загрузить профиль",
      });
    } finally {
      setLoading(false);
    }
  };

  useEffect(() => {
    fetchUser();
  }, []);

  const handleAvatarUpload = async (e: React.ChangeEvent<HTMLInputElement>) => {
    const file = e.target.files?.[0];
    if (!file) return;
    const formData = new FormData();
    formData.append("file", file);
    try {
      await apiClient.post("/user/me/avatar", formData, {
        headers: { "Content-Type": "multipart/form-data" },
      });
      showNotification({
        type: "success",
        title: "Успех",
        description: "Аватар обновлен",
      });
      fetchUser();
    } catch (error) {
      showNotification({
        type: "destructive",
        title: "Ошибка",
        description: "Не удалось загрузить аватар",
      });
    }
  };

  const handleDeleteAvatar = async () => {
    try {
      await apiClient.delete("/user/me/avatar");
      showNotification({
        type: "success",
        title: "Успех",
        description: "Аватар удален",
      });
      fetchUser();
    } catch (error) {
      showNotification({
        type: "destructive",
        title: "Ошибка",
        description: "Не удалось удалить аватар",
      });
    }
  };

  if (loading)
    return (
      <div className="min-h-[50vh] flex items-center justify-center">
        <Loader2 className="animate-spin size-8 text-primary" />
      </div>
    );
  if (!user) return null;

  const navItems = [
    { to: "/profile/edit", label: "Профиль", icon: User },
    { to: "/profile/security", label: "Безопасность", icon: Shield },
    { to: "/profile/sessions", label: "Сессии", icon: MonitorSmartphone },
    { to: "/profile/history", label: "История", icon: History },
  ];

  const backendUrl = import.meta.env.VITE_API_URL || "http://localhost:8000";
  const avatarSrc = user.avatar_url
    ? user.avatar_url.startsWith("http")
      ? user.avatar_url
      : `${backendUrl}/media/${user.avatar_url}`
    : null;

  return (
    <div className="w-full py-8 px-4 grid grid-cols-1 md:grid-cols-4 gap-8">
      {/* МЕНЮ ПРОФИЛЯ */}
      <aside className="flex flex-col gap-6 md:col-span-1">
        {/* Карточка пользователя (Только на ПК) */}
        <div className="hidden md:flex bg-card rounded-2xl border p-6 flex-col items-center text-center shadow-sm">
          <div className="relative group mb-4">
            <div className="size-24 rounded-full bg-muted overflow-hidden border-4 border-background shadow-sm flex items-center justify-center">
              {avatarSrc ? (
                <img
                  src={avatarSrc}
                  alt="Avatar"
                  className="w-full h-full object-cover"
                />
              ) : (
                <User className="size-10 text-muted-foreground" />
              )}
            </div>
            <div className="absolute inset-0 bg-black/50 rounded-full opacity-0 group-hover:opacity-100 flex items-center justify-center gap-2 transition-opacity">
              <label className="cursor-pointer p-2 bg-white/30 hover:bg-white/50 backdrop-blur-sm rounded-full text-white transition-all hover:scale-110 shadow-sm">
                <Camera className="size-4" />
                <input
                  type="file"
                  className="hidden"
                  accept="image/*"
                  onChange={handleAvatarUpload}
                />
              </label>
              {user.avatar_url && (
                <button
                  onClick={handleDeleteAvatar}
                  className="p-2 bg-white/30 hover:bg-white/50 backdrop-blur-sm rounded-full text-white transition-all hover:scale-110 shadow-sm"
                >
                  <Trash2 className="size-4" />
                </button>
              )}
            </div>
          </div>
          <h2 className="font-bold text-lg">
            {user.first_name} {user.last_name}
          </h2>
          <p className="text-sm text-muted-foreground">{user.email}</p>
        </div>

        {/* Навигация (Горизонтальная на мобилках, Вертикальная на ПК) */}
        <nav className="flex md:flex-col gap-2 overflow-x-auto pb-2 md:pb-0 scrollbar-hide">
          {navItems.map((item) => (
            <NavLink
              key={item.to}
              to={item.to}
              className={({ isActive }) =>
                cn(
                  "flex items-center whitespace-nowrap gap-3 px-4 py-3 rounded-xl text-sm font-medium transition-colors",
                  isActive
                    ? "bg-primary text-primary-foreground shadow-sm"
                    : "bg-card border border-transparent md:border-none md:bg-transparent text-muted-foreground hover:bg-muted hover:text-foreground",
                )
              }
            >
              <item.icon className="size-4" />
              {item.label}
            </NavLink>
          ))}
        </nav>
      </aside>

      {/* СОДЕРЖИМОЕ СТРАНИЦ */}
      <div className="md:col-span-3 min-w-0">
        <Outlet context={{ user, refreshUser: fetchUser }} />
      </div>
    </div>
  );
}

```

---

### `src/features/profile/pages/EditProfilePage.tsx`

```
import { useState } from "react";
import { motion } from "framer-motion";
import { apiClient } from "@/api";
import { parseError } from "@/lib/error-parser";
import { useNotifications } from "@/components/providers/notification-provider";
import { useProfile } from "../ProfileLayout";
import {
  Card,
  CardContent,
  CardDescription,
  CardHeader,
  CardTitle,
} from "@/components/ui/card";
import { Field, FieldLabel } from "@/components/ui/field";
import { Input } from "@/components/ui/input";
import { Button } from "@/components/ui/button";
import { Loader2 } from "lucide-react";

export default function EditProfilePage() {
  const { user, refreshUser } = useProfile();
  const { showNotification } = useNotifications();
  const [loading, setLoading] = useState(false);

  const [form, setForm] = useState({
    first_name: user.first_name || "",
    last_name: user.last_name || "",
  });

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    setLoading(true);
    try {
      await apiClient.put("/user/me", form);
      await refreshUser();
      showNotification({
        type: "success",
        title: "Сохранено",
        description: "Данные профиля успешно обновлены",
      });
    } catch (err) {
      showNotification({
        type: "destructive",
        title: "Ошибка",
        description: parseError(err),
      });
    } finally {
      setLoading(false);
    }
  };

  return (
    <motion.div
      initial={{ opacity: 0, y: 20 }}
      animate={{ opacity: 1, y: 0 }}
      className="space-y-8 max-w-2xl mx-auto sm:mx-0 pb-10 px-1"
    >
      <div>
        <h1 className="text-2xl font-black tracking-tight">
          Настройки профиля
        </h1>
        <p className="text-sm text-muted-foreground mt-1">
          Управление вашими личными данными.
        </p>
      </div>

      {/* Убираем синюю/яркую обводку (ring-0) и делаем мягкий border */}
      <Card className="border border-border/60 shadow-sm ring-0 outline-none">
        <CardHeader>
          <CardTitle>Личная информация</CardTitle>
          <CardDescription>Измените ваше имя и фамилию.</CardDescription>
        </CardHeader>
        <CardContent>
          <form onSubmit={handleSubmit} className="space-y-5 max-w-md">
            <Field>
              <FieldLabel className="text-muted-foreground ml-1">
                Имя
              </FieldLabel>
              <Input
                value={form.first_name}
                onChange={(e) =>
                  setForm({ ...form, first_name: e.target.value })
                }
                className="h-12 rounded-xl bg-muted/30 focus:bg-background transition-colors"
                required
              />
            </Field>
            <Field>
              <FieldLabel className="text-muted-foreground ml-1">
                Фамилия
              </FieldLabel>
              <Input
                value={form.last_name}
                onChange={(e) =>
                  setForm({ ...form, last_name: e.target.value })
                }
                className="h-12 rounded-xl bg-muted/30 focus:bg-background transition-colors"
                required
              />
            </Field>
            <Button
              disabled={loading}
              className="h-11 rounded-xl font-bold mt-2"
            >
              {loading && <Loader2 className="size-4 animate-spin mr-2" />}
              Сохранить изменения
            </Button>
          </form>
        </CardContent>
      </Card>
    </motion.div>
  );
}

```

---

### `src/features/profile/pages/HistoryPage.tsx`

```
import { motion } from "framer-motion";
import { TicketX } from "lucide-react";

export default function HistoryPage() {
  return (
    <motion.div
      initial={{ opacity: 0, y: 20 }}
      animate={{ opacity: 1, y: 0 }}
      className="space-y-8 h-full flex flex-col max-w-2xl mx-auto sm:mx-0 pb-10 px-1"
    >
      <div>
        <h1 className="text-2xl font-black tracking-tight">История покупок</h1>
        <p className="text-sm text-muted-foreground mt-1">
          Здесь будут отображаться ваши приобретенные билеты.
        </p>
      </div>

      <div className="flex-1 border-2 border-dashed border-border/60 rounded-3xl flex flex-col items-center justify-center p-12 text-center bg-muted/5 min-h-[400px]">
        <div className="bg-muted p-5 rounded-full mb-4 text-muted-foreground">
          <TicketX className="size-10" />
        </div>
        <h3 className="text-xl font-bold tracking-tight">
          У вас пока нет покупок
        </h3>
        <p className="text-muted-foreground text-sm max-w-sm mt-2">
          Как только вы приобретете билеты на сеанс, они отобразятся на этой
          странице.
        </p>
      </div>
    </motion.div>
  );
}

```

---

### `src/features/profile/pages/SecurityPage.tsx`

```
import { motion } from "framer-motion";
import { useProfile } from "../ProfileLayout";
import { TotpSettings } from "./security/TotpSettings";
import { PhoneSettings } from "./security/PhoneSettings";
import { EmailSettings } from "./security/EmailSettings";
import { PasswordSettings } from "./security/PasswordSettings";
import {
  Dialog,
  DialogContent,
  DialogHeader,
  DialogTitle,
  DialogTrigger,
  DialogOverlay,
} from "@/components/ui/dialog";
import {
  ShieldCheck,
  Smartphone,
  Lock,
  Mail,
  ChevronRight,
} from "lucide-react";
import { cn } from "@/lib/utils";

// Выносим ActionCard ВНЕ SecurityPage, чтобы он не пересоздавался при рендере!
const ActionCard = ({
  icon: Icon,
  title,
  description,
  badge,
  children,
}: any) => (
  <Dialog>
    <DialogTrigger asChild>
      <button className="group relative flex items-center gap-4 w-full p-5 bg-card hover:bg-accent/40 rounded-2xl border border-border transition-all text-left active:scale-[0.98] shadow-sm">
        <div className="p-3 rounded-xl bg-primary/10 text-primary group-hover:scale-110 transition-transform">
          <Icon className="size-6" />
        </div>
        <div className="flex-1 min-w-0">
          <div className="flex items-center gap-2">
            <h3 className="font-bold text-sm sm:text-base">{title}</h3>
            {badge && (
              <span className="text-[10px] bg-emerald-500/10 text-emerald-600 px-2 py-0.5 rounded-full uppercase font-black tracking-tight">
                {badge}
              </span>
            )}
          </div>
          <p className="text-xs text-muted-foreground mt-0.5 line-clamp-1">
            {description}
          </p>
        </div>
        <ChevronRight className="size-5 opacity-20 group-hover:opacity-100 transition-opacity" />
      </button>
    </DialogTrigger>

    <DialogOverlay className="ui-glass-overlay" />

    <DialogContent
      className={cn(
        "fixed top-[50%] left-[50%] translate-x-[-50%] translate-y-[-50%]",
        "w-[calc(100%-2rem)] sm:max-w-[425px]",
        "rounded-[2rem] p-6 sm:p-8",
        "ui-glass-content",
      )}
    >
      <DialogHeader>
        <DialogTitle className="text-xl font-bold">{title}</DialogTitle>
      </DialogHeader>
      {children}
    </DialogContent>
  </Dialog>
);

export default function SecurityPage() {
  const { user, refreshUser } = useProfile();

  return (
    <motion.div
      initial={{ opacity: 0, y: 20 }}
      animate={{ opacity: 1, y: 0 }}
      className="space-y-8 max-w-2xl mx-auto sm:mx-0 pb-10 px-1"
    >
      <div>
        <h1 className="text-2xl font-black tracking-tight">Безопасность</h1>
        <p className="text-sm text-muted-foreground mt-1">
          Настройки защиты аккаунта и авторизации.
        </p>
      </div>

      <div className="grid gap-3">
        <p className="text-[11px] font-bold uppercase text-muted-foreground tracking-widest ml-1">
          Защита входа
        </p>

        <ActionCard
          icon={ShieldCheck}
          title="Google Authenticator"
          description="Временные коды в приложении"
          badge={user.is_totp_enabled ? "Активно" : null}
        >
          <TotpSettings
            isEnabled={user.is_totp_enabled}
            onRefresh={refreshUser}
          />
        </ActionCard>

        <ActionCard
          icon={Smartphone}
          title="Номер телефона"
          description={user.phone || "Не привязан"}
          badge={user.is_phone_2fa_enabled ? "Привязан" : null}
        >
          <PhoneSettings
            phone={user.phone}
            isEnabled={user.is_phone_2fa_enabled}
            onRefresh={refreshUser}
          />
        </ActionCard>
      </div>

      <div className="grid gap-3">
        <p className="text-[11px] font-bold uppercase text-muted-foreground tracking-widest ml-1">
          Конфиденциальность
        </p>

        <ActionCard
          icon={Mail}
          title="Электронная почта"
          description={user.email}
        >
          <EmailSettings currentEmail={user.email} onRefresh={refreshUser} />
        </ActionCard>

        <ActionCard
          icon={Lock}
          title="Пароль"
          description="Изменить текущий пароль"
        >
          <PasswordSettings />
        </ActionCard>
      </div>
    </motion.div>
  );
}

```

---

### `src/features/profile/pages/SessionsPage.tsx`

```
import { useState, useEffect } from "react";
import { motion, AnimatePresence } from "framer-motion";
import { apiClient } from "@/api";
import { parseError } from "@/lib/error-parser";
import { useNotifications } from "@/components/providers/notification-provider";
import { Card, CardContent } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import {
  Monitor,
  Smartphone,
  Globe,
  Loader2,
  LogOut,
  ShieldAlert,
  Clock,
  MapPin,
} from "lucide-react";
import { cn } from "@/lib/utils";

type SessionInfo = {
  jti: string;
  ip_address: string;
  user_agent: string;
  created_at: string;
  expires_at: string;
  is_current: boolean;
};

// Анимации для списка
const containerVariants = {
  hidden: { opacity: 0 },
  visible: {
    opacity: 1,
    transition: { staggerChildren: 0.08 },
  },
};

const itemVariants = {
  hidden: { opacity: 0, y: 15, scale: 0.98 },
  visible: {
    opacity: 1,
    y: 0,
    scale: 1,
    transition: { type: "spring", stiffness: 300, damping: 25 },
  },
  exit: { opacity: 0, scale: 0.95, transition: { duration: 0.2 } },
};

export default function SessionsPage() {
  const { showNotification } = useNotifications();
  const [sessions, setSessions] = useState<SessionInfo[]>([]);
  const [loading, setLoading] = useState(true);
  const [revokingJti, setRevokingJti] = useState<string | null>(null);

  const fetchSessions = async () => {
    try {
      const res = await apiClient.get("/auth/sessions");
      // Сортируем: текущая сессия всегда первая
      const sorted = res.data.sort(
        (a: SessionInfo, b: SessionInfo) =>
          Number(b.is_current) - Number(a.is_current),
      );
      setSessions(sorted);
    } catch (err) {
      showNotification({
        type: "destructive",
        title: "Ошибка",
        description: parseError(err),
      });
    } finally {
      setLoading(false);
    }
  };

  useEffect(() => {
    fetchSessions();
  }, []);

  const handleRevoke = async (jti: string) => {
    setRevokingJti(jti);
    try {
      await apiClient.delete(`/auth/sessions/${jti}`);
      showNotification({
        type: "success",
        title: "Сессия завершена",
        description: "Доступ для устройства отозван",
      });
      setSessions((prev) => prev.filter((s) => s.jti !== jti));
    } catch (err) {
      showNotification({
        type: "destructive",
        title: "Ошибка",
        description: parseError(err),
      });
    } finally {
      setRevokingJti(null);
    }
  };

  const handleRevokeOther = async () => {
    if (!window.confirm("Завершить все сессии, кроме текущей?")) return;

    try {
      const res = await apiClient.delete("/auth/sessions/other");
      showNotification({
        type: "success",
        title: "Успех",
        description: res.data.detail || "Другие сессии завершены",
      });
      setSessions((prev) => prev.filter((s) => s.is_current));
    } catch (err) {
      showNotification({
        type: "destructive",
        title: "Ошибка",
        description: parseError(err),
      });
    }
  };

  const getDeviceIcon = (ua: string) => {
    const lowerUA = ua.toLowerCase();
    if (
      lowerUA.includes("mobi") ||
      lowerUA.includes("android") ||
      lowerUA.includes("iphone")
    ) {
      return <Smartphone className="size-5" />;
    }
    return <Monitor className="size-5" />;
  };

  const formatDate = (dateStr: string) => {
    return new Date(dateStr).toLocaleString("ru-RU", {
      day: "numeric",
      month: "long",
      hour: "2-digit",
      minute: "2-digit",
    });
  };

  if (loading) {
    return (
      <div className="flex flex-col items-center justify-center min-h-[400px] gap-4">
        <Loader2 className="animate-spin text-primary size-10" />
        <p className="text-sm text-muted-foreground animate-pulse font-medium">
          Получаем список активных устройств...
        </p>
      </div>
    );
  }

  return (
    <div className="max-w-3xl mx-auto space-y-8 pb-10">
      {/* Шапка страницы */}
      <div className="flex flex-col sm:flex-row sm:items-end justify-between gap-6 px-1">
        <motion.div
          initial={{ opacity: 0, x: -20 }}
          animate={{ opacity: 1, x: 0 }}
        >
          <h1 className="text-3xl font-black tracking-tight">
            Активные сессии
          </h1>
          <p className="text-muted-foreground mt-1">
            Устройства, которые имеют доступ к вашему аккаунту.
          </p>
        </motion.div>

        <AnimatePresence>
          {sessions.length > 1 && (
            <motion.div
              initial={{ opacity: 0, scale: 0.9 }}
              animate={{ opacity: 1, scale: 1 }}
              exit={{ opacity: 0, scale: 0.9 }}
            >
              <Button
                variant="destructive"
                size="sm"
                onClick={handleRevokeOther}
                className="rounded-xl gap-2 font-bold shadow-md hover:shadow-destructive/20 transition-all text-white"
              >
                <ShieldAlert className="size-4 " />
                Выйти на других устройствах
              </Button>
            </motion.div>
          )}
        </AnimatePresence>
      </div>

      {/* Список сессий */}
      <motion.div
        className="grid gap-4"
        variants={containerVariants}
        initial="hidden"
        animate="visible"
      >
        <AnimatePresence mode="popLayout">
          {sessions.map((session) => (
            <motion.div
              key={session.jti}
              variants={itemVariants}
              layout
              exit="exit"
            >
              <Card
                className={cn(
                  "overflow-hidden transition-all duration-300 border-border/60",
                  session.is_current
                    ? "ring-2 ring-primary/20 bg-primary/[0.01] border-primary/30"
                    : "hover:border-primary/20 hover:shadow-md",
                )}
              >
                <CardContent className="p-0">
                  <div className="p-5 flex items-start justify-between gap-4">
                    <div className="flex gap-4 min-w-0">
                      {/* Иконка устройства */}
                      <div
                        className={cn(
                          "size-12 rounded-2xl flex items-center justify-center shrink-0 border transition-colors",
                          session.is_current
                            ? "bg-primary text-primary-foreground border-primary"
                            : "bg-muted text-muted-foreground border-border",
                        )}
                      >
                        {getDeviceIcon(session.user_agent)}
                      </div>

                      {/* Инфо */}
                      <div className="min-w-0 flex flex-col gap-1">
                        <div className="flex items-center gap-2 flex-wrap">
                          <span className="font-bold text-base tracking-tight">
                            {session.ip_address}
                          </span>
                          {session.is_current && (
                            <span className="bg-emerald-500 text-white text-[10px] uppercase px-2 py-0.5 rounded-full font-black tracking-widest">
                              Это устройство
                            </span>
                          )}
                        </div>

                        <div className="flex flex-col gap-1.5 mt-1">
                          <div className="flex items-center gap-2 text-xs text-muted-foreground">
                            <Globe className="size-3.5 shrink-0 opacity-70" />
                            <span className="truncate opacity-90 text-wrap">
                              {session.user_agent}
                            </span>
                          </div>

                          <div className="flex items-center gap-4">
                            <div className="flex items-center gap-1.5 text-[11px] text-muted-foreground font-medium">
                              <Clock className="size-3.5 opacity-70" />
                              Вход: {formatDate(session.created_at)}
                            </div>
                            <div className="flex items-center gap-1.5 text-[11px] text-muted-foreground font-medium">
                              <MapPin className="size-3.5 opacity-70" />
                              Сессия до:{" "}
                              {new Date(
                                session.expires_at,
                              ).toLocaleDateString()}
                            </div>
                          </div>
                        </div>
                      </div>
                    </div>

                    {/* Кнопка выхода */}
                    {!session.is_current && (
                      <Button
                        variant="ghost"
                        size="icon"
                        disabled={revokingJti === session.jti}
                        onClick={() => handleRevoke(session.jti)}
                        className="rounded-xl text-muted-foreground hover:text-destructive hover:bg-destructive/10 shrink-0 self-center"
                      >
                        {revokingJti === session.jti ? (
                          <Loader2 className="size-5 animate-spin" />
                        ) : (
                          <LogOut className="size-5" />
                        )}
                      </Button>
                    )}
                  </div>
                </CardContent>
              </Card>
            </motion.div>
          ))}
        </AnimatePresence>
      </motion.div>

      {/* Подсказка безопасности */}
      <motion.div
        initial={{ opacity: 0 }}
        animate={{ opacity: 1 }}
        transition={{ delay: 0.5 }}
        className="bg-amber-500/5 border border-amber-500/20 rounded-2xl p-4 flex gap-3"
      >
        <ShieldAlert className="size-5 text-amber-600 shrink-0 mt-0.5" />
        <div className="text-xs text-amber-800/80 leading-relaxed">
          <p className="font-bold text-amber-800 mb-1">Совет по безопасности</p>
          Если вы видите незнакомое устройство или IP-адрес, немедленно
          завершите эту сессию и смените пароль в настройках безопасности.
        </div>
      </motion.div>
    </div>
  );
}

```

---

### `src/features/profile/pages/security/EmailSettings.tsx`

```
import { useState } from "react";
import { motion, AnimatePresence } from "framer-motion";
import { apiClient } from "@/api";
import { parseError } from "@/lib/error-parser";
import { useNotifications } from "@/components/providers/notification-provider";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Field, FieldLabel } from "@/components/ui/field";
import {
  InputOTP,
  InputOTPGroup,
  InputOTPSlot,
} from "@/components/ui/input-otp";
import { Mail, Loader2, AtSign } from "lucide-react";

export function EmailSettings({
  currentEmail,
  onRefresh,
}: {
  currentEmail: string;
  onRefresh: () => void;
}) {
  const { showNotification } = useNotifications();
  const [step, setStep] = useState<"idle" | "input" | "code">("idle");
  const [newEmail, setNewEmail] = useState("");
  const [code, setCode] = useState("");
  const [loading, setLoading] = useState(false);

  const handleRequest = async () => {
    setLoading(true);
    try {
      await apiClient.post("/user/me/email/request", { new_email: newEmail });
      setStep("code");
      showNotification({
        type: "success",
        title: "Код отправлен",
        description: `Проверьте ${newEmail}`,
      });
    } catch (err) {
      showNotification({
        type: "destructive",
        title: "Ошибка",
        description: parseError(err),
      });
    } finally {
      setLoading(false);
    }
  };

  const handleConfirm = async () => {
    setLoading(true);
    try {
      await apiClient.post("/user/me/email/confirm", {
        new_email: newEmail,
        code,
      });
      showNotification({
        type: "success",
        title: "Email изменен",
        description: "Адрес успешно обновлен",
      });
      setStep("idle");
      setNewEmail("");
      setCode("");
      onRefresh();
    } catch (err) {
      showNotification({
        type: "destructive",
        title: "Ошибка",
        description: parseError(err),
      });
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="py-2">
      <AnimatePresence mode="wait">
        {step === "idle" && (
          <motion.div
            key="idle"
            initial={{ opacity: 0, y: 10 }}
            animate={{ opacity: 1, y: 0 }}
            exit={{ opacity: 0, y: -10 }}
            className="flex flex-col items-center text-center gap-6"
          >
            <div className="p-5 rounded-full bg-indigo-500/10 text-indigo-500">
              <Mail className="size-12" />
            </div>
            <div className="max-w-[300px] space-y-1">
              <h3 className="text-lg font-bold tracking-tight">
                Электронная почта
              </h3>
              <p className="text-sm text-muted-foreground font-medium">
                {currentEmail}
              </p>
            </div>
            <Button
              type="button"
              onClick={() => setStep("input")}
              className="w-full h-11 rounded-xl font-bold"
            >
              Изменить сейчас
            </Button>
          </motion.div>
        )}

        {step === "input" && (
          <motion.div
            key="input"
            initial={{ opacity: 0, scale: 0.95 }}
            animate={{ opacity: 1, scale: 1 }}
            exit={{ opacity: 0, scale: 0.95 }}
            className="space-y-6"
          >
            <Field>
              <FieldLabel className="text-muted-foreground ml-1">
                Новый Email
              </FieldLabel>
              <div className="relative">
                <AtSign className="absolute left-4 top-1/2 -translate-y-1/2 size-5 text-muted-foreground" />
                <Input
                  type="email"
                  value={newEmail}
                  onChange={(e) => setNewEmail(e.target.value)}
                  placeholder="new@example.com"
                  className="pl-12 h-14 rounded-2xl text-lg tracking-wide bg-muted/30 focus:bg-background transition-colors"
                  autoFocus
                />
              </div>
            </Field>
            <div className="flex gap-3">
              <Button
                type="button"
                onClick={handleRequest}
                disabled={!newEmail || loading}
                className="flex-1 h-12 rounded-xl font-bold"
              >
                {loading ? <Loader2 className="animate-spin" /> : "Далее"}
              </Button>
              <Button
                type="button"
                variant="ghost"
                onClick={() => setStep("idle")}
                className="flex-1 h-12 rounded-xl font-bold"
              >
                Отмена
              </Button>
            </div>
          </motion.div>
        )}

        {step === "code" && (
          <motion.div
            key="code"
            initial={{ opacity: 0, scale: 0.95 }}
            animate={{ opacity: 1, scale: 1 }}
            exit={{ opacity: 0, scale: 0.95 }}
            className="space-y-6 text-center"
          >
            <div className="p-4 bg-indigo-500/5 rounded-2xl border border-indigo-500/20">
              <Mail className="size-8 text-indigo-500 mx-auto mb-2" />
              <p className="text-sm font-bold text-indigo-600">
                Подтверждение почты
              </p>
              <p className="text-xs text-muted-foreground mt-1">
                Введите 6-значный код, отправленный на {newEmail}
              </p>
            </div>
            <div className="flex justify-center">
              <InputOTP
                maxLength={6}
                value={code}
                onChange={setCode}
                disabled={loading}
                autoFocus
              >
                <InputOTPGroup className="gap-2">
                  {[...Array(6)].map((_, i) => (
                    <InputOTPSlot
                      key={i}
                      index={i}
                      className="size-11 sm:size-12 rounded-xl border-2 text-lg font-bold"
                    />
                  ))}
                </InputOTPGroup>
              </InputOTP>
            </div>
            <div className="flex gap-3">
              <Button
                type="button"
                onClick={handleConfirm}
                disabled={code.length < 6 || loading}
                className="flex-1 h-11 rounded-xl font-bold"
              >
                Подтвердить
              </Button>
              <Button
                type="button"
                variant="ghost"
                onClick={() => setStep("input")}
                className="flex-1 h-11 rounded-xl font-bold"
              >
                Назад
              </Button>
            </div>
          </motion.div>
        )}
      </AnimatePresence>
    </div>
  );
}

```

---

### `src/features/profile/pages/security/PasswordSettings.tsx`

```
import { useState } from "react";
import { motion, AnimatePresence } from "framer-motion";
import { apiClient } from "@/api";
import { parseError } from "@/lib/error-parser";
import { useNotifications } from "@/components/providers/notification-provider";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Field, FieldLabel } from "@/components/ui/field";
import {
  InputOTP,
  InputOTPGroup,
  InputOTPSlot,
} from "@/components/ui/input-otp";
import { KeyRound, Loader2, Lock } from "lucide-react";

export function PasswordSettings() {
  const { showNotification } = useNotifications();
  const [step, setStep] = useState<"idle" | "form" | "code">("idle");
  const [loading, setLoading] = useState(false);
  const [form, setForm] = useState({ old_password: "", new_password: "" });
  const [code, setCode] = useState("");

  const handleRequest = async () => {
    setLoading(true);
    try {
      await apiClient.post("/user/me/password/request", {
        old_password: form.old_password,
      });
      setStep("code");
      showNotification({
        type: "success",
        title: "Код отправлен",
        description: "Проверьте ваш текущий Email",
      });
    } catch (err) {
      showNotification({
        type: "destructive",
        title: "Ошибка",
        description: parseError(err),
      });
    } finally {
      setLoading(false);
    }
  };

  const handleConfirm = async () => {
    setLoading(true);
    try {
      await apiClient.post("/user/me/password/change", { ...form, code });
      showNotification({
        type: "success",
        title: "Успешно",
        description: "Пароль успешно изменен",
      });
      setStep("idle");
      setForm({ old_password: "", new_password: "" });
      setCode("");
    } catch (err) {
      showNotification({
        type: "destructive",
        title: "Ошибка",
        description: parseError(err),
      });
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="py-2">
      <AnimatePresence mode="wait">
        {step === "idle" && (
          <motion.div
            key="idle"
            initial={{ opacity: 0, y: 10 }}
            animate={{ opacity: 1, y: 0 }}
            exit={{ opacity: 0, y: -10 }}
            className="flex flex-col items-center text-center gap-6"
          >
            <div className="p-5 rounded-full bg-amber-500/10 text-amber-500">
              <Lock className="size-12" />
            </div>
            <div className="max-w-[300px] space-y-1">
              <h3 className="text-lg font-bold tracking-tight">
                Пароль аккаунта
              </h3>
              <p className="text-sm text-muted-foreground">
                Регулярное обновление пароля повышает безопасность аккаунта.
              </p>
            </div>
            <Button
              type="button"
              onClick={() => setStep("form")}
              className="w-full h-11 rounded-xl font-bold"
            >
              Изменить сейчас
            </Button>
          </motion.div>
        )}

        {step === "form" && (
          <motion.div
            key="form"
            initial={{ opacity: 0, scale: 0.95 }}
            animate={{ opacity: 1, scale: 1 }}
            exit={{ opacity: 0, scale: 0.95 }}
            className="space-y-5"
          >
            <Field>
              <FieldLabel className="text-muted-foreground ml-1">
                Текущий пароль
              </FieldLabel>
              <div className="relative">
                <Lock className="absolute left-4 top-1/2 -translate-y-1/2 size-5 text-muted-foreground" />
                <Input
                  type="password"
                  value={form.old_password}
                  onChange={(e) =>
                    setForm({ ...form, old_password: e.target.value })
                  }
                  className="pl-12 h-14 rounded-2xl text-lg bg-muted/30 focus:bg-background transition-colors"
                  autoFocus
                />
              </div>
            </Field>
            <Field>
              <FieldLabel className="text-muted-foreground ml-1">
                Новый пароль
              </FieldLabel>
              <div className="relative">
                <KeyRound className="absolute left-4 top-1/2 -translate-y-1/2 size-5 text-muted-foreground" />
                <Input
                  type="password"
                  value={form.new_password}
                  onChange={(e) =>
                    setForm({ ...form, new_password: e.target.value })
                  }
                  className="pl-12 h-14 rounded-2xl text-lg bg-muted/30 focus:bg-background transition-colors"
                />
              </div>
            </Field>

            <div className="flex gap-3 mt-2">
              <Button
                type="button"
                onClick={handleRequest}
                disabled={!form.old_password || !form.new_password || loading}
                className="flex-1 h-12 rounded-xl font-bold"
              >
                {loading ? (
                  <Loader2 className="animate-spin" />
                ) : (
                  "Запросить смену"
                )}
              </Button>
              <Button
                type="button"
                variant="ghost"
                onClick={() => {
                  setStep("idle");
                  setForm({ old_password: "", new_password: "" });
                }}
                className="flex-1 h-12 rounded-xl font-bold"
              >
                Отмена
              </Button>
            </div>
          </motion.div>
        )}

        {step === "code" && (
          <motion.div
            key="code"
            initial={{ opacity: 0, scale: 0.95 }}
            animate={{ opacity: 1, scale: 1 }}
            exit={{ opacity: 0, scale: 0.95 }}
            className="space-y-6 text-center"
          >
            <div className="p-4 bg-amber-500/5 rounded-2xl border border-amber-500/20">
              <KeyRound className="size-8 text-amber-500 mx-auto mb-2" />
              <p className="text-sm font-bold text-amber-600">Смена пароля</p>
              <p className="text-xs text-muted-foreground mt-1">
                Введите код подтверждения из письма
              </p>
            </div>
            <div className="flex justify-center">
              <InputOTP
                maxLength={6}
                value={code}
                onChange={setCode}
                disabled={loading}
                autoFocus
              >
                <InputOTPGroup className="gap-2">
                  {[...Array(6)].map((_, i) => (
                    <InputOTPSlot
                      key={i}
                      index={i}
                      className="size-11 sm:size-12 rounded-xl border-2 text-lg font-bold"
                    />
                  ))}
                </InputOTPGroup>
              </InputOTP>
            </div>
            <div className="flex gap-3">
              <Button
                type="button"
                onClick={handleConfirm}
                disabled={code.length < 6 || loading}
                className="flex-1 h-11 rounded-xl font-bold"
              >
                Сохранить
              </Button>
              <Button
                type="button"
                variant="ghost"
                onClick={() => setStep("form")}
                className="flex-1 h-11 rounded-xl font-bold"
              >
                Назад
              </Button>
            </div>
          </motion.div>
        )}
      </AnimatePresence>
    </div>
  );
}

```

---

### `src/features/profile/pages/security/PhoneSettings.tsx`

```
import { useState } from "react";
import { motion, AnimatePresence } from "framer-motion";
import { apiClient } from "@/api";
import { parseError } from "@/lib/error-parser";
import { useNotifications } from "@/components/providers/notification-provider";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Field, FieldLabel } from "@/components/ui/field";
import {
  InputOTP,
  InputOTPGroup,
  InputOTPSlot,
} from "@/components/ui/input-otp";
import {
  Smartphone,
  Loader2,
  PhoneIncoming,
  Trash2,
  Phone,
} from "lucide-react";
import { cn } from "@/lib/utils";
import { SecureDisableStep } from "./SecureDisableStep";

export function PhoneSettings({
  phone,
  isEnabled,
  onRefresh,
}: {
  phone: string | null;
  isEnabled: boolean;
  onRefresh: () => void;
}) {
  const { showNotification } = useNotifications();

  const [step, setStep] = useState<"idle" | "input" | "otp_call" | "disabling">(
    "idle",
  );
  const [inputPhone, setInputPhone] = useState(phone || "");
  const [code, setCode] = useState("");
  const [loading, setLoading] = useState(false);

  const dangerButtonClass = cn(
    "group/button inline-flex shrink-0 items-center justify-center border bg-clip-padding text-sm font-medium whitespace-nowrap transition-all outline-none select-none active:translate-y-px disabled:pointer-events-none disabled:opacity-50",
    "h-11 rounded-xl px-6 gap-2 w-full sm:w-auto",
    "border-border bg-background text-foreground font-bold",
    "hover:bg-destructive/5 hover:text-destructive hover:border-destructive/30",
  );

  const handleInit = async () => {
    if (isEnabled) {
      setLoading(true);
      try {
        await apiClient.post("/auth/phone/disable/email-request");
        setStep("disabling");
      } catch (err) {
        showNotification({
          type: "destructive",
          title: "Ошибка",
          description: parseError(err),
        });
      } finally {
        setLoading(false);
      }
    } else {
      setStep("input");
    }
  };

  const handleRequestCall = async () => {
    setLoading(true);
    try {
      await apiClient.post("/auth/phone/bind/request", { phone: inputPhone });
      setStep("otp_call");
      showNotification({
        type: "success",
        title: "Звонок заказан",
        description: "Ожидайте входящий звонок",
      });
    } catch (err) {
      showNotification({
        type: "destructive",
        title: "Ошибка",
        description: parseError(err),
      });
    } finally {
      setLoading(false);
    }
  };

  const handleConfirm = async () => {
    setLoading(true);
    try {
      if (step === "otp_call") {
        await apiClient.post("/auth/phone/bind/confirm", {
          phone: inputPhone,
          code,
        });
      } else {
        await apiClient.post("/auth/phone/disable/email-confirm", { code });
      }
      showNotification({
        type: "success",
        title: "Успешно",
        description: "Данные обновлены",
      });
      setStep("idle");
      setCode("");
      onRefresh();
    } catch (err) {
      showNotification({
        type: "destructive",
        title: "Ошибка",
        description: parseError(err),
      });
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="py-2">
      <AnimatePresence mode="wait">
        {step === "idle" && (
          <motion.div
            key="idle"
            initial={{ opacity: 0, y: 10 }}
            animate={{ opacity: 1, y: 0 }}
            exit={{ opacity: 0, y: -10 }}
            className="flex flex-col items-center text-center gap-6"
          >
            <div
              className={cn(
                "p-5 rounded-full transition-all duration-500",
                isEnabled
                  ? "bg-blue-500/10 text-blue-500 scale-110"
                  : "bg-muted text-muted-foreground",
              )}
            >
              <Smartphone className="size-12" />
            </div>
            <div className="max-w-[300px] space-y-1">
              <h3 className="text-lg font-bold tracking-tight">
                {isEnabled ? "Телефон привязан" : "Привязка телефона"}
              </h3>
              <p className="text-sm text-muted-foreground">
                {isEnabled
                  ? `Текущий номер: ${phone}`
                  : "Защитите аккаунт подтверждением через звонок."}
              </p>
            </div>
            {isEnabled ? (
              <button
                type="button"
                onClick={handleInit}
                className={dangerButtonClass}
              >
                {loading ? (
                  <Loader2 className="animate-spin size-4" />
                ) : (
                  <Trash2 className="size-4" />
                )}{" "}
                Отвязать номер
              </button>
            ) : (
              <Button
                type="button"
                onClick={handleInit}
                className="w-full h-11 rounded-xl font-bold"
              >
                Настроить сейчас
              </Button>
            )}
          </motion.div>
        )}

        {step === "input" && (
          <motion.div
            key="input"
            initial={{ opacity: 0, scale: 0.95 }}
            animate={{ opacity: 1, scale: 1 }}
            exit={{ opacity: 0, scale: 0.95 }}
            className="space-y-6"
          >
            <Field>
              <FieldLabel className="text-muted-foreground ml-1">
                Новый номер телефона
              </FieldLabel>
              <div className="relative">
                <Phone className="absolute left-4 top-1/2 -translate-y-1/2 size-5 text-muted-foreground" />
                <Input
                  value={inputPhone}
                  onChange={(e) => setInputPhone(e.target.value)}
                  placeholder="79991234567"
                  className="pl-12 h-14 rounded-2xl text-lg font-medium tracking-wide bg-muted/30 focus:bg-background transition-colors"
                  autoFocus
                />
              </div>
            </Field>
            <div className="flex gap-3">
              <Button
                type="button"
                onClick={handleRequestCall}
                disabled={inputPhone.length < 10 || loading}
                className="flex-1 h-12 rounded-xl font-bold"
              >
                {loading ? (
                  <Loader2 className="animate-spin" />
                ) : (
                  "Получить код"
                )}
              </Button>
              <Button
                type="button"
                variant="ghost"
                onClick={() => setStep("idle")}
                className="flex-1 h-12 rounded-xl font-bold"
              >
                Отмена
              </Button>
            </div>
          </motion.div>
        )}

        {step === "otp_call" && (
          <motion.div
            key="otp_call"
            initial={{ opacity: 0, scale: 0.95 }}
            animate={{ opacity: 1, scale: 1 }}
            exit={{ opacity: 0, scale: 0.95 }}
            className="space-y-6 text-center"
          >
            <div className="p-4 bg-blue-500/5 rounded-2xl border border-blue-500/20">
              <PhoneIncoming className="size-8 text-blue-500 mx-auto mb-2" />
              <p className="text-sm font-bold text-blue-600">Входящий звонок</p>
              <p className="text-xs text-muted-foreground mt-1">
                Введите 4 последние цифры входящего номера
              </p>
            </div>
            <div className="flex justify-center">
              <InputOTP
                maxLength={4}
                value={code}
                onChange={setCode}
                disabled={loading}
                autoFocus
              >
                <InputOTPGroup className="gap-2">
                  {[...Array(4)].map((_, i) => (
                    <InputOTPSlot
                      key={i}
                      index={i}
                      className="size-12 rounded-xl border-2 text-lg font-bold"
                    />
                  ))}
                </InputOTPGroup>
              </InputOTP>
            </div>
            <div className="flex gap-3">
              <Button
                type="button"
                onClick={handleConfirm}
                disabled={code.length < 4 || loading}
                className="flex-1 h-11 rounded-xl font-bold"
              >
                Подтвердить
              </Button>
              <Button
                type="button"
                variant="ghost"
                onClick={() => setStep("input")}
                className="flex-1 h-11 rounded-xl font-bold"
              >
                Назад
              </Button>
            </div>
          </motion.div>
        )}

        {step === "disabling" && (
          <SecureDisableStep
            code={code}
            setCode={setCode}
            onConfirm={handleConfirm}
            onBack={() => {
              setStep("idle");
              setCode("");
            }}
            loading={loading}
            title="Отвязка номера"
            buttonText="Отвязать"
          />
        )}
      </AnimatePresence>
    </div>
  );
}

```

---

### `src/features/profile/pages/security/SecureDisableStep.tsx`

```
import { motion } from "framer-motion";
import { ShieldAlert, Loader2 } from "lucide-react";
import { Button } from "@/components/ui/button";
import {
  InputOTP,
  InputOTPGroup,
  InputOTPSlot,
} from "@/components/ui/input-otp";

interface SecureDisableStepProps {
  code: string;
  setCode: (val: string) => void;
  onConfirm: () => void;
  onBack: () => void;
  loading: boolean;
  title?: string;
  description?: string;
  buttonText?: string;
}

export function SecureDisableStep({
  code,
  setCode,
  onConfirm,
  onBack,
  loading,
  title = "Безопасное отключение",
  description = "Мы отправили код подтверждения на вашу электронную почту. Введите его ниже.",
  buttonText = "Отключить",
}: SecureDisableStepProps) {
  return (
    <motion.div
      key="disabling-step"
      initial={{ opacity: 0, scale: 0.95 }}
      animate={{ opacity: 1, scale: 1 }}
      exit={{ opacity: 0, scale: 0.95 }}
      className="space-y-6"
    >
      <div className="p-4 bg-destructive/5 rounded-2xl border border-destructive/20 text-center">
        <ShieldAlert className="size-8 text-destructive mx-auto mb-2" />
        <p className="text-sm font-bold text-destructive uppercase tracking-tight">
          {title}
        </p>
        <p className="text-xs text-muted-foreground mt-1">{description}</p>
      </div>

      <div className="flex justify-center">
        <InputOTP
          maxLength={6}
          value={code}
          onChange={setCode}
          disabled={loading}
          autoFocus
        >
          <InputOTPGroup className="gap-2">
            {[...Array(6)].map((_, i) => (
              <InputOTPSlot
                key={i}
                index={i}
                className="relative flex items-center justify-center rounded-xl border-2 border-input bg-background font-black transition-all duration-200 outline-none size-11 sm:size-12 text-lg"
              />
            ))}
          </InputOTPGroup>
        </InputOTP>
      </div>

      <div className="flex gap-3">
        <Button
          variant="destructive"
          onClick={onConfirm}
          disabled={code.length < 6 || loading}
          className="flex-1 h-11 rounded-xl shadow-md bg-destructive/10 text-destructive hover:bg-destructive/20 border-transparent"
        >
          {loading && <Loader2 className="animate-spin mr-2" />}
          {buttonText}
        </Button>
        <Button
          variant="ghost"
          onClick={onBack}
          className="flex-1 h-11 rounded-xl"
        >
          Назад
        </Button>
      </div>
    </motion.div>
  );
}

```

---

### `src/features/profile/pages/security/TotpSettings.tsx`

```
// src/features/profile/pages/security/TotpSettings.tsx
import { useState, useEffect } from "react";
import { QRCodeSVG } from "qrcode.react";
import { motion, AnimatePresence } from "framer-motion";
import { apiClient } from "@/api";
import { parseError } from "@/lib/error-parser";
import { useNotifications } from "@/components/providers/notification-provider";
import { Button } from "@/components/ui/button";
import {
  InputOTP,
  InputOTPGroup,
  InputOTPSlot,
} from "@/components/ui/input-otp";
import {
  ShieldCheck,
  Loader2,
  Copy,
  Check,
  Smartphone,
  Trash2,
} from "lucide-react";
import { cn } from "@/lib/utils";
import { SecureDisableStep } from "./SecureDisableStep";

export function TotpSettings({
  isEnabled,
  onRefresh,
}: {
  isEnabled: boolean;
  onRefresh: () => void;
}) {
  const { showNotification } = useNotifications();

  const [step, setStep] = useState<"idle" | "setup" | "disabling">("idle");
  const [setupData, setSetupData] = useState<{
    secret: string;
    url: string;
  } | null>(null);
  const [code, setCode] = useState("");
  const [loading, setLoading] = useState(false);
  const [copied, setCopied] = useState(false);
  const [isMobile, setIsMobile] = useState(false);

  useEffect(() => {
    setIsMobile(/iPhone|iPad|iPod|Android/i.test(navigator.userAgent));
  }, []);

  // Тот самый стиль кнопки с серым бордером и мягким красным ховером
  const dangerButtonClass = cn(
    "group/button inline-flex shrink-0 items-center justify-center border bg-clip-padding text-sm font-medium whitespace-nowrap transition-all outline-none select-none active:translate-y-px disabled:pointer-events-none disabled:opacity-50",
    "h-11 rounded-xl px-6 gap-2 w-full sm:w-auto",
    "border-border bg-background text-foreground font-bold",
    "hover:bg-destructive/5 hover:text-destructive hover:border-destructive/30",
  );

  const copyToClipboard = () => {
    if (!setupData) return;
    navigator.clipboard.writeText(setupData.secret);
    setCopied(true);
    setTimeout(() => setCopied(false), 2000);
    showNotification({
      type: "success",
      title: "Скопировано",
      description: "Ключ в буфере обмена",
    });
  };

  const handleInit = async () => {
    setLoading(true);
    try {
      if (isEnabled) {
        await apiClient.post("/auth/totp/disable/request");
        setStep("disabling");
      } else {
        const res = await apiClient.get("/auth/totp/setup");
        setSetupData(res.data);
        setStep("setup");
      }
    } catch (err) {
      showNotification({
        type: "destructive",
        title: "Ошибка",
        description: parseError(err),
      });
    } finally {
      setLoading(false);
    }
  };

  const handleConfirmAction = async () => {
    setLoading(true);
    try {
      const endpoint =
        step === "setup" ? "/auth/totp/enable" : "/auth/totp/disable/confirm";
      await apiClient.post(endpoint, { code });

      showNotification({
        type: "success",
        title: "Успешно",
        description: isEnabled ? "2FA отключена" : "2FA активирована",
      });

      setStep("idle");
      setCode("");
      onRefresh();
    } catch (err) {
      showNotification({
        type: "destructive",
        title: "Ошибка",
        description: parseError(err),
      });
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="py-2">
      <AnimatePresence mode="wait">
        {/* IDLE: СТАТУС И ВКЛ/ВЫКЛ */}
        {step === "idle" && (
          <motion.div
            key="idle"
            initial={{ opacity: 0, y: 10 }}
            animate={{ opacity: 1, y: 0 }}
            exit={{ opacity: 0, y: -10 }}
            className="flex flex-col items-center text-center gap-6"
          >
            <div
              className={cn(
                "p-5 rounded-full transition-all duration-500",
                isEnabled
                  ? "bg-emerald-500/10 text-emerald-500 scale-110"
                  : "bg-muted text-muted-foreground",
              )}
            >
              <ShieldCheck className="size-12" />
            </div>
            <div className="max-w-[300px] space-y-1">
              <h3 className="text-lg font-bold tracking-tight">
                Google Authenticator
              </h3>
              <p className="text-sm text-muted-foreground">
                {isEnabled
                  ? "Ваш аккаунт защищен временными кодами."
                  : "Используйте приложение для генерации кодов подтверждения."}
              </p>
            </div>

            {isEnabled ? (
              <button
                onClick={handleInit}
                className={dangerButtonClass}
                disabled={loading}
              >
                {loading ? (
                  <Loader2 className="animate-spin size-4" />
                ) : (
                  <Trash2 className="size-4" />
                )}
                Отключить защиту
              </button>
            ) : (
              <Button
                onClick={handleInit}
                disabled={loading}
                className="h-11 px-10 rounded-xl font-bold"
              >
                Настроить защиту
              </Button>
            )}
          </motion.div>
        )}

        {/* SETUP: QR И ПЕРВИЧНЫЙ КОД */}
        {step === "setup" && (
          <motion.div
            key="setup"
            initial={{ opacity: 0, scale: 0.95 }}
            animate={{ opacity: 1, scale: 1 }}
            className="space-y-6"
          >
            <div className="flex flex-col items-center gap-6">
              {!isMobile ? (
                <div className="p-4 bg-white rounded-2xl shadow-inner border-[10px] border-white">
                  <QRCodeSVG value={setupData?.url || ""} size={160} />
                </div>
              ) : (
                <Button
                  asChild
                  className="w-full h-14 rounded-2xl gap-3 text-lg font-bold"
                >
                  <a href={setupData?.url}>
                    <Smartphone className="size-6" /> Открыть в приложении
                  </a>
                </Button>
              )}

              <div
                onClick={copyToClipboard}
                className="group relative w-full p-4 bg-muted/40 hover:bg-muted/80 rounded-2xl border-2 border-dashed border-border cursor-pointer transition-all active:scale-[0.98]"
              >
                <div className="flex items-center justify-between mb-1">
                  <p className="text-[10px] uppercase font-bold text-muted-foreground tracking-widest">
                    Секретный ключ
                  </p>
                  <Check
                    className={cn(
                      "size-3 text-emerald-500 transition-opacity",
                      copied ? "opacity-100" : "opacity-0",
                    )}
                  />
                </div>
                <div className="flex items-center justify-between">
                  <code className="text-sm font-mono font-bold tracking-wider">
                    {setupData?.secret}
                  </code>
                  <Copy className="size-4 opacity-30 group-hover:opacity-100 transition-opacity" />
                </div>
              </div>

              <div className="w-full space-y-4">
                <p className="text-center text-sm font-medium">
                  Введите код из приложения
                </p>
                <div className="flex justify-center">
                  <InputOTP
                    maxLength={6}
                    value={code}
                    onChange={setCode}
                    disabled={loading}
                    autoFocus
                  >
                    <InputOTPGroup>
                      {[...Array(6)].map((_, i) => (
                        <InputOTPSlot
                          key={i}
                          index={i}
                          className="size-11 sm:size-12 text-lg rounded-lg"
                        />
                      ))}
                    </InputOTPGroup>
                  </InputOTP>
                </div>
              </div>
            </div>

            <div className="flex gap-3">
              <Button
                onClick={handleConfirmAction}
                disabled={code.length < 6 || loading}
                className="flex-1 h-11 rounded-xl font-bold"
              >
                Активировать
              </Button>
              <Button
                variant="ghost"
                onClick={() => setStep("idle")}
                className="flex-1 h-11 rounded-xl font-bold"
              >
                Отмена
              </Button>
            </div>
          </motion.div>
        )}

        {/* DISABLING: ОБЩИЙ КОМПОНЕНТ ДЛЯ ПОДТВЕРЖДЕНИЯ ПО ПОЧТЕ */}
        {step === "disabling" && (
          <SecureDisableStep
            code={code}
            setCode={setCode}
            onConfirm={handleConfirmAction}
            onBack={() => {
              setStep("idle");
              setCode("");
            }}
            loading={loading}
            title="Отключение 2FA"
          />
        )}
      </AnimatePresence>
    </div>
  );
}

```

---

### `src/hooks/use-mobile.ts`

```typescript
import * as React from "react";

const MOBILE_BREAKPOINT = 768;

export function useIsMobile() {
  const [isMobile, setIsMobile] = React.useState<boolean | undefined>(
    undefined,
  );

  React.useEffect(() => {
    const mql = window.matchMedia(`(max-width: ${MOBILE_BREAKPOINT - 1}px)`);
    const onChange = () => {
      setIsMobile(window.innerWidth < MOBILE_BREAKPOINT);
    };
    mql.addEventListener("change", onChange);
    setIsMobile(window.innerWidth < MOBILE_BREAKPOINT);
    return () => mql.removeEventListener("change", onChange);
  }, []);

  return !!isMobile;
}
```

---

### `src/lib/error-parser.ts`

```typescript
// src/lib/error-parser.ts
export const parseError = (err: any): string => {
  const detail = err?.response?.data?.detail;
  if (!detail) return "Произошла непредвиденная ошибка на сервере.";

  // Если FastAPI вернул массив ошибок валидации (Pydantic 422 Unprocessable Entity)
  if (Array.isArray(detail)) {
    const messages = detail.map((e: any) => {
      // Ловим вашу конкретную ошибку email
      if (e.msg.includes("value is not a valid email address")) {
        return "Введите корректный адрес электронной почты.";
      }
      if (e.msg.includes("String should have at least")) {
        return "Поле слишком короткое.";
      }
      return e.msg;
    });
    return messages.join(" ");
  }

  // Если это просто строка
  return typeof detail === "string" ? detail : JSON.stringify(detail);
};
```

---

### `src/lib/utils.ts`

```typescript
import { clsx, type ClassValue } from "clsx";
import { twMerge } from "tailwind-merge";

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}
```

---

### `src/pages/HomePage.tsx`

```
import { useEffect, useState } from "react";
import { apiClient } from "@/api";

export default function HomePage() {
  const [data, setData] = useState<any>(null);

  useEffect(() => {
    apiClient
      .get("/auth/verify")
      .then((res) => setData(res.data))
      .catch(() => {
        localStorage.removeItem("access_token");
        window.location.href = "/login";
      });
  }, []);

  return (
    <div className="w-full flex flex-col p-4 sm:p-8">
      <h1 className="text-2xl font-black tracking-tight mb-4">
        Главная страница
      </h1>
      <p className="text-muted-foreground mb-6">
        Добро пожаловать. Ваши данные сессии:
      </p>

      <pre className="bg-card p-6 rounded-2xl border shadow-sm w-full overflow-x-auto text-sm font-mono">
        {JSON.stringify(data, null, 2)}
      </pre>
    </div>
  );
}

```
