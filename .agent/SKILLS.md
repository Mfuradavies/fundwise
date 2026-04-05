# SKILL.md — Fundwise Project Coding Standard

**Project:** Fundwise Personal Finance Tracker  
**Stack:** Vue.js 3 (Composition API) · Firebase Auth · Cloud Firestore · Chart.js · Pinia · Vue Router  
**Timeline:** April 20 – May 20, 2026  
**Author:** GS Rugando TSS Level 3 SOD

---

## 0. Read This First

This file is the single source of truth for how code is written in this project.
Every component, composable, store, and Firebase call must follow these rules.
Before writing any code, re-read the relevant section of this file.

The goal is not just working code — it is code that:

- Can be debugged at 11pm under pressure
- Can be read by your teacher without explanation
- Will not silently fail and show the user a broken screen
- Keeps each file doing exactly one job

---

## 1. Project Structure

```
fundwise/
  public/
    favicon.svg
  src/
    assets/
      fonts/                  ← Inter font files (.woff2)
      images/                 ← undraw illustrations for empty states
    styles/
      variables.css           ← ALL CSS custom properties (colors, spacing, radii)
      main.css                ← Global resets and base styles only. Import variables.css first.
    firebase/
      config.js               ← Firebase app init + export db, auth
    composables/
      useAuth.js              ← onAuthStateChanged wrapper
      useTransactions.js      ← all Firestore ops for transactions
      useBudgets.js           ← all Firestore ops for budgets
      useGoals.js             ← all Firestore ops for goals
      useRecurring.js         ← all Firestore ops for recurring
    stores/
      authStore.js            ← Pinia: current user state
      transactionStore.js     ← Pinia: cached transactions list
    router/
      index.js                ← routes + navigation guard
    components/
      layout/
        AppSidebar.vue
        AppHeader.vue
      ui/
        BaseButton.vue
        BaseInput.vue
        BaseCard.vue
        BaseModal.vue
        LoadingSpinner.vue
        EmptyState.vue
        ErrorMessage.vue
      dashboard/
        BudgetAllocationBar.vue
        SpendingChart.vue
        GoalPreviewCard.vue
        RecentTransactions.vue
      transactions/
        TransactionList.vue
        TransactionRow.vue
        TransactionModal.vue
      goals/
        GoalCard.vue
        GoalProgressRing.vue
      recurring/
        RecurringItem.vue
    views/
      LoginView.vue
      RegisterView.vue
      DashboardView.vue
      TransactionsView.vue
      BudgetView.vue
      GoalsView.vue
      RecurringView.vue
    App.vue
    main.js
```

**Rules:**

- Views are page-level containers. They fetch data and pass it down as props. They contain no business logic.
- Components are dumb by default. They receive props, emit events, render UI.
- Composables own all Firebase logic. No component ever calls `addDoc` or `getDocs` directly.
- Stores own shared reactive state. Components read from stores, not from local data when that data is needed elsewhere.

---

## 2. Firebase Setup

### `src/firebase/config.js`

```javascript
import { initializeApp } from "firebase/app";
import { getFirestore } from "firebase/firestore";
import { getAuth } from "firebase/auth";

const firebaseConfig = {
    apiKey: import.meta.env.VITE_FIREBASE_API_KEY,
    authDomain: import.meta.env
        .VITE_FIREBASE_AUTH_DOMAIN,
    projectId: import.meta.env
        .VITE_FIREBASE_PROJECT_ID,
    storageBucket: import.meta.env
        .VITE_FIREBASE_STORAGE_BUCKET,
    messagingSenderId: import.meta.env
        .VITE_FIREBASE_MESSAGING_SENDER_ID,
    appId: import.meta.env.VITE_FIREBASE_APP_ID,
};

const app = initializeApp(firebaseConfig);

export const db = getFirestore(app);
export const auth = getAuth(app);
```

**Rules:**

- NEVER hardcode Firebase keys in source code. Always use `.env` variables prefixed with `VITE_`.
- Create a `.env` file at the project root and add it to `.gitignore` immediately on Day 1.
- Create a `.env.example` file with empty values so teammates know which keys are needed.
- Only `config.js` imports from Firebase. Everything else imports `db` and `auth` from `config.js`.

```
# .env (never commit this)
VITE_FIREBASE_API_KEY=your_key_here
VITE_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_project.appspot.com
VITE_FIREBASE_MESSAGING_SENDER_ID=123456789
VITE_FIREBASE_APP_ID=1:123:web:abc123
```

---

## 3. Firestore Data Model

All collections are flat at the root level. Each document includes a `uid` field
matching `auth.currentUser.uid`. This is how Firestore Security Rules enforce
that users only access their own data.

### Collections

```
transactions/{docId}
  uid: string          ← Firebase Auth user ID
  type: 'income' | 'expense'
  amount: number       ← always stored in smallest unit (e.g. RWF, no decimals needed)
  category: string     ← 'Essentials' | 'Lifestyle' | 'Occasional' | 'Others'
  date: Timestamp      ← Firestore Timestamp, NOT a plain string
  note: string         ← optional, default ''
  createdAt: Timestamp ← set server-side using serverTimestamp()

budgets/{docId}
  uid: string
  category: string
  limit: number
  month: string        ← 'YYYY-MM' format e.g. '2026-04'

goals/{docId}
  uid: string
  name: string
  targetAmount: number
  savedAmount: number  ← updated manually by the user
  deadline: Timestamp
  emoji: string        ← e.g. '✈️', '🏠', '🚗'

recurring/{docId}
  uid: string
  name: string
  amount: number
  frequency: 'monthly' | 'weekly'
  nextDate: Timestamp
```

**Rules:**

- Always use `serverTimestamp()` for `createdAt`. Never use `new Date()` for fields that record when a document was created.
- Always use Firestore `Timestamp` objects for date fields. Never store dates as plain strings like `'2026-04-20'` — they cannot be sorted or filtered reliably.
- When reading a Timestamp back from Firestore for display, convert with `timestamp.toDate()`.
- Every query MUST include a `where('uid', '==', currentUser.uid)` clause. Never query a collection without filtering by uid.

---

## 4. Composable Pattern (Firebase Logic)

Every Firestore collection gets its own composable in `src/composables/`.
This is where ALL database logic lives. No exceptions.

### Standard composable structure

```javascript
// src/composables/useTransactions.js
import { ref } from "vue";
import {
    collection,
    query,
    where,
    orderBy,
    getDocs,
    addDoc,
    updateDoc,
    deleteDoc,
    doc,
    serverTimestamp,
    Timestamp,
} from "firebase/firestore";
import { db, auth } from "@/firebase/config";

// ─── helpers ─────────────────────────────────────────────────────────────────

function currentUid() {
    const user = auth.currentUser;
    if (!user)
        throw new Error(
            "[useTransactions] No authenticated user found.",
        );
    return user.uid;
}

// ─── composable ──────────────────────────────────────────────────────────────

export function useTransactions() {
    const transactions = ref([]);
    const loading = ref(false);
    const error = ref(null);

    // ── fetch ────────────────────────────────────────────────────────────────

    async function fetchTransactions(
        month = null,
    ) {
        loading.value = true;
        error.value = null;

        try {
            const uid = currentUid();
            const col = collection(
                db,
                "transactions",
            );

            let q = query(
                col,
                where("uid", "==", uid),
                orderBy("date", "desc"),
            );

            // optional month filter: '2026-04'
            if (month) {
                const [year, mo] = month
                    .split("-")
                    .map(Number);
                const start = Timestamp.fromDate(
                    new Date(year, mo - 1, 1),
                );
                const end = Timestamp.fromDate(
                    new Date(year, mo, 1),
                );
                q = query(
                    col,
                    where("uid", "==", uid),
                    where("date", ">=", start),
                    where("date", "<", end),
                    orderBy("date", "desc"),
                );
            }

            const snapshot = await getDocs(q);
            transactions.value =
                snapshot.docs.map((d) => ({
                    id: d.id,
                    ...d.data(),
                    // convert Timestamp → JS Date immediately on read
                    date:
                        d.data().date?.toDate() ??
                        null,
                    createdAt:
                        d
                            .data()
                            .createdAt?.toDate() ??
                        null,
                }));
        } catch (err) {
            error.value =
                "Failed to load transactions. Please try again.";
            console.error(
                "[useTransactions.fetchTransactions]",
                err,
            );
        } finally {
            loading.value = false;
        }
    }

    // ── add ──────────────────────────────────────────────────────────────────

    async function addTransaction(payload) {
        error.value = null;

        // validate before touching Firestore
        if (
            !payload.amount ||
            payload.amount <= 0
        ) {
            error.value =
                "Amount must be greater than zero.";
            return false;
        }
        if (!payload.category) {
            error.value =
                "Please select a category.";
            return false;
        }
        if (!payload.date) {
            error.value = "Please select a date.";
            return false;
        }

        try {
            const uid = currentUid();
            await addDoc(
                collection(db, "transactions"),
                {
                    uid,
                    type: payload.type,
                    amount: Number(
                        payload.amount,
                    ),
                    category: payload.category,
                    date: Timestamp.fromDate(
                        new Date(payload.date),
                    ),
                    note:
                        payload.note?.trim() ??
                        "",
                    createdAt: serverTimestamp(),
                },
            );
            await fetchTransactions(); // refresh list after write
            return true;
        } catch (err) {
            error.value =
                "Failed to save transaction. Please try again.";
            console.error(
                "[useTransactions.addTransaction]",
                err,
            );
            return false;
        }
    }

    // ── update ───────────────────────────────────────────────────────────────

    async function updateTransaction(
        id,
        payload,
    ) {
        error.value = null;
        try {
            const ref = doc(
                db,
                "transactions",
                id,
            );
            await updateDoc(ref, {
                type: payload.type,
                amount: Number(payload.amount),
                category: payload.category,
                date: Timestamp.fromDate(
                    new Date(payload.date),
                ),
                note: payload.note?.trim() ?? "",
            });
            await fetchTransactions();
            return true;
        } catch (err) {
            error.value =
                "Failed to update transaction. Please try again.";
            console.error(
                "[useTransactions.updateTransaction]",
                err,
            );
            return false;
        }
    }

    // ── delete ───────────────────────────────────────────────────────────────

    async function deleteTransaction(id) {
        error.value = null;
        try {
            await deleteDoc(
                doc(db, "transactions", id),
            );
            await fetchTransactions();
            return true;
        } catch (err) {
            error.value =
                "Failed to delete transaction. Please try again.";
            console.error(
                "[useTransactions.deleteTransaction]",
                err,
            );
            return false;
        }
    }

    return {
        transactions,
        loading,
        error,
        fetchTransactions,
        addTransaction,
        updateTransaction,
        deleteTransaction,
    };
}
```

**Rules:**

- Every composable exposes exactly: `{ data, loading, error, ...functions }`.
- `loading` starts `false`, goes `true` at the start of async work, always returns to `false` in `finally`.
- `error` is always a human-readable string (not an Error object). Components display `error.value` directly in the UI.
- Every `catch` block must: (1) set `error.value` to a friendly message AND (2) `console.error` with a tag like `[useTransactions.addTransaction]` so you can find it instantly in DevTools.
- Validate all user input BEFORE the try block. Never let invalid data reach Firestore.
- After every write (add/update/delete), call the fetch function to keep the UI in sync.
- Return `true` on success and `false` on failure from write functions. Components check this return value to decide whether to close a modal or show an error.

---

## 5. Vue Component Pattern

### Standard component structure

```vue
<!-- src/components/transactions/TransactionModal.vue -->
<script setup>
// 1. imports (external libraries first, then internal)
import { ref, computed, watch } from "vue";
import { useTransactions } from "@/composables/useTransactions";
import BaseButton from "@/components/ui/BaseButton.vue";
import BaseInput from "@/components/ui/BaseInput.vue";

// 2. props and emits — always define both explicitly
const props = defineProps({
    transaction: { type: Object, default: null }, // null = add mode, object = edit mode
    open: { type: Boolean, required: true },
});
const emit = defineEmits(["close"]);

// 3. composables
const {
    addTransaction,
    updateTransaction,
    loading,
    error,
} = useTransactions();

// 4. local reactive state — only state that belongs to THIS component
const form = ref({
    type: "expense",
    amount: "",
    category: "",
    date: new Date().toISOString().split("T")[0], // default to today
    note: "",
});

// 5. computed
const isEditMode = computed(
    () => props.transaction !== null,
);
const title = computed(() =>
    isEditMode.value
        ? "Edit Transaction"
        : "Add Transaction",
);

// 6. watchers — populate form when editing
watch(
    () => props.transaction,
    (tx) => {
        if (tx) {
            form.value = {
                type: tx.type,
                amount: tx.amount,
                category: tx.category,
                date:
                    tx.date
                        ?.toISOString()
                        .split("T")[0] ?? "",
                note: tx.note,
            };
        } else {
            resetForm();
        }
    },
    { immediate: true },
);

// 7. functions — named clearly, one job each
function resetForm() {
    form.value = {
        type: "expense",
        amount: "",
        category: "",
        date: new Date()
            .toISOString()
            .split("T")[0],
        note: "",
    };
}

async function handleSubmit() {
    const success = isEditMode.value
        ? await updateTransaction(
              props.transaction.id,
              form.value,
          )
        : await addTransaction(form.value);

    if (success) {
        resetForm();
        emit("close");
    }
    // if not success, error.value is already set by the composable — display it in template
}

function handleClose() {
    resetForm();
    emit("close");
}
</script>

<template>
    <div
        v-if="open"
        class="modal-overlay"
        @click.self="handleClose"
    >
        <div class="modal">
            <h2>{{ title }}</h2>

            <!-- Always show errors prominently -->
            <p v-if="error" class="error-message">
                {{ error }}
            </p>

            <form @submit.prevent="handleSubmit">
                <!-- form fields -->
                <BaseInput
                    v-model="form.amount"
                    label="Amount"
                    type="number"
                    required
                />
                <!-- ... other fields ... -->
                <div class="modal-actions">
                    <BaseButton
                        type="button"
                        variant="ghost"
                        @click="handleClose"
                        >Cancel</BaseButton
                    >
                    <BaseButton
                        type="submit"
                        :loading="loading"
                    >
                        {{
                            isEditMode
                                ? "Save Changes"
                                : "Add Transaction"
                        }}
                    </BaseButton>
                </div>
            </form>
        </div>
    </div>
</template>

<style scoped>
/* scoped styles only — nothing that should be global goes here */
.modal-overlay {
    position: fixed;
    inset: 0;
    background: rgba(0, 0, 0, 0.45);
    display: flex;
    align-items: center;
    justify-content: center;
    z-index: 100;
}
.modal {
    background: var(--color-surface);
    border-radius: var(--radius-lg);
    padding: 2rem;
    width: 100%;
    max-width: 480px;
}
.error-message {
    color: var(--color-danger);
    font-size: 0.875rem;
    margin-bottom: 1rem;
    padding: 0.75rem;
    background: var(--color-danger-light);
    border-radius: var(--radius-sm);
}
</style>
```

**Rules:**

- Always use `<script setup>` — never Options API.
- Section order inside `<script setup>` must always be: imports → props/emits → composables → local state → computed → watchers → functions. Consistency makes scanning fast.
- Every prop must have a `type` and either `required: true` or a `default`.
- Never use `$emit` inline in the template. Always define a named handler function (e.g. `handleClose`) and call emit inside it.
- Never write logic inside the template. `v-if` conditions should reference computed properties or simple `ref` booleans, not expressions like `v-if="transactions.length > 0 && !loading && user"`.
- Always show `error.value` in the template when a composable provides it.
- Always disable or show a spinner on submit buttons while `loading` is true.
- Use `@click.self` on modal overlays so clicking the background closes the modal.

---

## 6. Authentication Pattern

### `src/composables/useAuth.js`

```javascript
import { ref } from "vue";
import {
    createUserWithEmailAndPassword,
    signInWithEmailAndPassword,
    signOut,
    onAuthStateChanged,
} from "firebase/auth";
import { auth } from "@/firebase/config";
import { useAuthStore } from "@/stores/authStore";

export function useAuth() {
    const loading = ref(false);
    const error = ref(null);
    const authStore = useAuthStore();

    async function register(email, password) {
        loading.value = true;
        error.value = null;
        try {
            const { user } =
                await createUserWithEmailAndPassword(
                    auth,
                    email,
                    password,
                );
            authStore.setUser(user);
            return true;
        } catch (err) {
            error.value = friendlyAuthError(
                err.code,
            );
            console.error(
                "[useAuth.register]",
                err,
            );
            return false;
        } finally {
            loading.value = false;
        }
    }

    async function login(email, password) {
        loading.value = true;
        error.value = null;
        try {
            const { user } =
                await signInWithEmailAndPassword(
                    auth,
                    email,
                    password,
                );
            authStore.setUser(user);
            return true;
        } catch (err) {
            error.value = friendlyAuthError(
                err.code,
            );
            console.error("[useAuth.login]", err);
            return false;
        } finally {
            loading.value = false;
        }
    }

    async function logout() {
        try {
            await signOut(auth);
            authStore.clearUser();
        } catch (err) {
            console.error(
                "[useAuth.logout]",
                err,
            );
        }
    }

    // Convert Firebase's cryptic error codes to human-readable messages
    function friendlyAuthError(code) {
        const messages = {
            "auth/email-already-in-use":
                "An account with this email already exists.",
            "auth/invalid-email":
                "Please enter a valid email address.",
            "auth/weak-password":
                "Password must be at least 6 characters.",
            "auth/user-not-found":
                "No account found with this email.",
            "auth/wrong-password":
                "Incorrect password. Please try again.",
            "auth/too-many-requests":
                "Too many attempts. Please wait a moment and try again.",
            "auth/network-request-failed":
                "Network error. Please check your connection.",
        };
        return (
            messages[code] ??
            "Something went wrong. Please try again."
        );
    }

    return {
        loading,
        error,
        register,
        login,
        logout,
    };
}
```

**Rules:**

- Firebase Auth error codes like `auth/wrong-password` must NEVER be shown to the user. Always pass them through `friendlyAuthError()`.
- `onAuthStateChanged` is called once at the app level in `App.vue` or `main.js`, not inside individual components.
- The auth store is the single source of truth for whether a user is logged in. Components read from the store — they never call `auth.currentUser` directly.

### `src/stores/authStore.js`

```javascript
import { defineStore } from "pinia";
import { ref, computed } from "vue";

export const useAuthStore = defineStore(
    "auth",
    () => {
        const user = ref(null);
        const authReady = ref(false); // true once onAuthStateChanged fires for the first time

        const isLoggedIn = computed(
            () => user.value !== null,
        );

        function setUser(firebaseUser) {
            user.value = firebaseUser;
        }

        function clearUser() {
            user.value = null;
        }

        function setAuthReady() {
            authReady.value = true;
        }

        return {
            user,
            authReady,
            isLoggedIn,
            setUser,
            clearUser,
            setAuthReady,
        };
    },
);
```

---

## 7. Router & Navigation Guard

### `src/router/index.js`

```javascript
import {
    createRouter,
    createWebHistory,
} from "vue-router";
import { onAuthStateChanged } from "firebase/auth";
import { auth } from "@/firebase/config";
import { useAuthStore } from "@/stores/authStore";

const routes = [
    { path: "/", redirect: "/dashboard" },
    {
        path: "/login",
        component: () =>
            import("@/views/LoginView.vue"),
        meta: { public: true },
    },
    {
        path: "/register",
        component: () =>
            import("@/views/RegisterView.vue"),
        meta: { public: true },
    },
    {
        path: "/dashboard",
        component: () =>
            import("@/views/DashboardView.vue"),
        meta: { requiresAuth: true },
    },
    {
        path: "/transactions",
        component: () =>
            import("@/views/TransactionsView.vue"),
        meta: { requiresAuth: true },
    },
    {
        path: "/budgets",
        component: () =>
            import("@/views/BudgetView.vue"),
        meta: { requiresAuth: true },
    },
    {
        path: "/goals",
        component: () =>
            import("@/views/GoalsView.vue"),
        meta: { requiresAuth: true },
    },
    {
        path: "/recurring",
        component: () =>
            import("@/views/RecurringView.vue"),
        meta: { requiresAuth: true },
    },
    {
        path: "/:pathMatch(.*)*",
        redirect: "/dashboard",
    }, // catch-all
];

const router = createRouter({
    history: createWebHistory(),
    routes,
});

// Wait for Firebase to resolve auth state before allowing navigation.
// Without this, the guard runs before onAuthStateChanged fires and
// redirects logged-in users to /login on every hard refresh.
let authResolved = false;

function waitForAuth() {
    return new Promise((resolve) => {
        if (authResolved) return resolve();
        const unsubscribe = onAuthStateChanged(
            auth,
            () => {
                authResolved = true;
                unsubscribe();
                resolve();
            },
        );
    });
}

router.beforeEach(async (to) => {
    await waitForAuth();

    const authStore = useAuthStore();

    if (
        to.meta.requiresAuth &&
        !authStore.isLoggedIn
    ) {
        return { path: "/login" };
    }

    if (to.meta.public && authStore.isLoggedIn) {
        return { path: "/dashboard" };
    }
});

export default router;
```

**Rules:**

- All protected routes must have `meta: { requiresAuth: true }`.
- All public-only routes (login, register) must have `meta: { public: true }`.
- The `waitForAuth()` pattern is mandatory. Without it, hard-refreshing any protected page will flash the login screen before redirecting back — a classic Firebase bug that confuses users and teachers alike.
- Use lazy imports (`() => import(...)`) for all views. This keeps the initial bundle small.

---

## 8. CSS Variables

### `src/styles/variables.css`

```css
:root {
    /* Brand */
    --color-primary: #6c47ff;
    --color-primary-light: #ede9ff;
    --color-primary-dark: #4f32cc;

    /* Semantic */
    --color-success: #059669;
    --color-success-light: #d1fae5;
    --color-danger: #dc2626;
    --color-danger-light: #fee2e2;
    --color-warning: #d97706;
    --color-warning-light: #fef3c7;

    /* Neutrals */
    --color-dark: #1a1a2e;
    --color-surface: #ffffff;
    --color-surface-2: #f9fafb;
    --color-border: #e5e7eb;
    --color-text-primary: #111827;
    --color-text-secondary: #6b7280;
    --color-text-muted: #9ca3af;

    /* Sidebar */
    --color-sidebar-bg: #1a1a2e;
    --color-sidebar-text: #c4b5fd;
    --color-sidebar-active: #6c47ff;

    /* Spacing */
    --space-xs: 0.25rem;
    --space-sm: 0.5rem;
    --space-md: 1rem;
    --space-lg: 1.5rem;
    --space-xl: 2rem;
    --space-2xl: 3rem;

    /* Radii */
    --radius-sm: 6px;
    --radius-md: 10px;
    --radius-lg: 16px;
    --radius-full: 9999px;

    /* Shadows */
    --shadow-sm: 0 1px 3px rgba(0, 0, 0, 0.08);
    --shadow-md: 0 4px 12px rgba(0, 0, 0, 0.08);

    /* Sidebar width */
    --sidebar-width: 220px;

    /* Transitions */
    --transition: 150ms ease;
}
```

**Rules:**

- Never hardcode a hex color anywhere in a component's `<style>`. Always reference a CSS variable.
- If a new color is needed that is not in variables.css, add it to variables.css first, then use it.
- Never use magic numbers for spacing (`margin: 23px`). Always use a spacing variable or a multiple of `0.25rem`.

---

## 9. Chart.js Integration

```javascript
// src/components/dashboard/SpendingChart.vue
import { ref, onMounted, watch } from "vue";
import {
    Chart,
    LineElement,
    PointElement,
    LinearScale,
    CategoryScale,
    Filler,
    Tooltip,
} from "chart.js";

Chart.register(
    LineElement,
    PointElement,
    LinearScale,
    CategoryScale,
    Filler,
    Tooltip,
);

// Only register what you use. Never import 'chart.js/auto' — it adds 200kb you don't need.
```

```vue
<template>
    <canvas ref="chartCanvas"></canvas>
</template>

<script setup>
import {
    ref,
    onMounted,
    onUnmounted,
    watch,
} from "vue";
import { Chart } from "chart.js";

const props = defineProps({
    labels: { type: Array, required: true }, // ['6 Jul', '7 Jul', ...]
    thisMonth: { type: Array, required: true }, // [120, 200, 350, ...]
    lastMonth: { type: Array, required: true },
});

const chartCanvas = ref(null);
let chartInstance = null;

function buildChart() {
    if (chartInstance) {
        chartInstance.destroy(); // always destroy before rebuilding
    }
    chartInstance = new Chart(chartCanvas.value, {
        type: "line",
        data: {
            labels: props.labels,
            datasets: [
                {
                    label: "This month",
                    data: props.thisMonth,
                    borderColor: "#6C47FF",
                    backgroundColor:
                        "rgba(108, 71, 255, 0.08)",
                    fill: true,
                    tension: 0.4,
                    pointRadius: 4,
                },
                {
                    label: "Last month",
                    data: props.lastMonth,
                    borderColor: "#9CA3AF",
                    borderDash: [5, 5],
                    fill: false,
                    tension: 0.4,
                    pointRadius: 0,
                },
            ],
        },
        options: {
            responsive: true,
            maintainAspectRatio: false,
            plugins: {
                legend: { display: false },
            },
            scales: {
                y: {
                    beginAtZero: true,
                    grid: { color: "#F3F4F6" },
                },
                x: { grid: { display: false } },
            },
        },
    });
}

onMounted(() => buildChart());

// Rebuild chart when data changes
watch(
    () => [
        props.labels,
        props.thisMonth,
        props.lastMonth,
    ],
    () => buildChart(),
    { deep: true },
);

// Critical: destroy chart instance when component unmounts to prevent memory leaks
onUnmounted(() => {
    if (chartInstance) chartInstance.destroy();
});
</script>
```

**Rules:**

- Always call `chartInstance.destroy()` in `onUnmounted`. Failing to do this causes a known Chart.js memory leak and a console warning about canvas reuse.
- Always call `chartInstance.destroy()` before rebuilding a chart when data changes.
- Never import `chart.js/auto`. Register only the components you use.
- Never put raw data processing (summing, grouping, filtering) inside the chart component. The parent view/composable prepares the data; the chart component only renders it.

---

## 10. Error Handling Rules

There are three types of errors in this app. Handle each differently.

### Type 1 — User input errors

Caught before any async call. Set `error.value` to a clear message. Never throw.

```javascript
if (!payload.amount || payload.amount <= 0) {
    error.value =
        "Amount must be greater than zero.";
    return false;
}
```

### Type 2 — Firebase operation errors

Caught in `catch` blocks inside composables. Set `error.value` AND `console.error` with a tag.

```javascript
} catch (err) {
  error.value = 'Failed to save. Please try again.'
  console.error('[useGoals.addGoal]', err)
  return false
}
```

### Type 3 — Auth errors

Caught in `useAuth.js`. Always passed through `friendlyAuthError(err.code)`.

**Global rule:**
The user must NEVER see:

- A blank white screen with no explanation
- A raw Firebase error message like `FirebaseError: [code]/permission-denied`
- An infinite loading spinner with no timeout feedback

Every view that fetches data must render three states: `loading`, `error`, and `data`.

```vue
<template>
    <LoadingSpinner v-if="loading" />
    <ErrorMessage
        v-else-if="error"
        :message="error"
        @retry="fetchTransactions"
    />
    <TransactionList
        v-else
        :transactions="transactions"
    />
</template>
```

---

## 11. Git Commit Rules

Every commit must follow this format:

```
type: short description in present tense

Examples:
feat: add transaction modal with Firestore write
fix: resolve chart not destroying on unmount
style: update sidebar active state color
refactor: extract budget logic into useBudgets composable
docs: add firebase setup instructions to README
chore: add .env.example file
```

**Types:** `feat` | `fix` | `style` | `refactor` | `docs` | `chore`

**Rules:**

- Commit after every working feature — not at the end of the day with 300 changed lines.
- Never commit a broken state. If you break something, fix it before committing.
- Never commit `.env` — check `.gitignore` before every first commit.
- Write commit messages as if your teacher will read them. They will.

---

## 12. Debugging Checklist

When something is not working, go through this list in order before asking for help:

1. **Check the browser console** — is there a red error? Read it fully before doing anything else.
2. **Check the Network tab** — is the Firebase request being made? Is it returning an error?
3. **Check `auth.currentUser`** — open the console and type `import('/src/firebase/config.js').then(m => console.log(m.auth.currentUser))`. Is the user null when it shouldn't be?
4. **Check Firestore rules** — go to Firebase Console → Firestore → Rules. Are the rules blocking the query?
5. **Check the `where('uid', '==', uid)` clause** — is `uid` actually defined at the time of the query?
6. **Check Timestamps** — are you storing a plain string where a Timestamp is expected?
7. **Check `loading` state** — is `loading` stuck at `true` because an error was thrown before the `finally` block? (This is why `finally` is mandatory.)
8. **Add a `console.log` before and after the Firestore call** — confirm the function is being called and what data it receives.
9. **Check Vue DevTools** — inspect the component's props and emits. Is the parent passing the right data?
10. **Check the composable return** — is the component destructuring the right property name from the composable?

---

## 13. Things That Are Forbidden

- `any` Firebase keys in source code that gets committed to GitHub
- Calling `addDoc`, `getDocs`, `updateDoc`, or `deleteDoc` from inside a Vue component directly
- Showing raw Firebase error codes or messages to the user
- A `catch` block that is empty or only has `console.log`
- A `loading` ref that is set to `true` but never set back to `false`
- Querying Firestore without a `where('uid', '==', uid)` filter
- Storing dates as plain strings in Firestore
- Importing `chart.js/auto`
- Committing `.env` to GitHub
- Using `var` — always use `const` or `let`
- Inline styles in templates (`style="color: red"`) — use CSS variables and classes

---

_Last updated: April 2026 — Fundwise v1.0 development cycle_
