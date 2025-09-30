# Upgrading to React Router from Remix

## TLDR

- **What is released?**: [A new package](https://shopify.dev/docs/api/shopify-app-react-router) & [template](https://github.com/Shopify/shopify-app-template-react-router)
- **Polaris web components:** RR package is all-in on [Polaris web components](https://shopify.dev/docs/api/app-home/using-polaris-components). These work nicely with React.
- **A simpler package**: REST, non-embedded and `AppProxyForm` have low adoption and won't be ported from Remix.

## Early access

The July 2025 release is an early access release. Most apps will be fine to adopt React Router. If you encounter issues [please provide feedback](https://github.com/Shopify/shopify-app-template-react-router/issues).

## Why upgrade

**It's very similar:** The RR package is a fork of the Remix package and the most commonly used API's are not changing.

**Detailed migration:** We're detailing each step and providing example migration branches. As we migrate more apps we'll improve this guide even more.

**Polaris Web Components:** The RR package uses [Polaris Web Components](https://shopify.dev/docs/api/app-home/using-polaris-components), which automatically match Shopify's admin design and update as the platform evolves. This provides merchants with a consistent experience, reduces your maintenance overhead, and allows you to focus on core business functionality. These components share APIs with other Shopify surfaces, simplifying development.

**Limited Remix V3 Support:** The RR template will be prioritized over the Remix template. Support for the Remix package in its current state will be limited to critical security issues.

## We're removing some features

Some features with very low adoption are being removed from the RR package. Don't worry: Most Remix apps don't use these features and there are alternatives. These features will still be supported by Shopify, they just won't be part of the RR package.

### REST

If you don't use REST you can skip this section.

We previously communicated we are [all in on GraphQL](https://www.shopify.com/ca/partners/blog/all-in-on-graphql) and added a [future flag to the Remix package to remove REST](https://github.com/Shopify/shopify-app-js/blob/main/packages/apps/shopify-app-remix/CHANGELOG.md#minor-changes-3). We have removed REST from the RR package.

You can either migrate to GraphQL, or [use the REST client directly](https://github.com/Shopify/shopify-app-js/tree/main/packages/api-clients/admin-api-client#rest-client).

Most Remix apps do not use REST and are unaffected by this change.

### Non-embedded support

If you don't know what this means, your app is probably embedded. You can skip this section if your app is embedded.

Around 2% of Remix apps render in a separate tab or window (Non-embedded). This merchant UX is not as good so we are dropping support for this in the RR package. If your app is not embedded you can migrate to embedded, or stay on the Remix package.

Around 98% of Remix apps are unaffected by this change.

### Auth-code flow

If your app was created after January 25th 2024 and remained embedded, or if your adopted the [`unstable_newEmbeddedAuthStrategy` future flag](https://github.com/Shopify/shopify-app-template-remix/blob/main/app/shopify.server.ts#L20) you can skip this section.

Let's explain 2 auth strategies:

- **Auth Code flow**: This is our legacy mechanism. It supports non-embedded & embedded. It has an inferior merchant UX. It is enabled if the [`unstable_newEmbeddedAuthStrategy` future flag](https://github.com/Shopify/shopify-app-template-remix/blob/main/app/shopify.server.ts#L20) is not true
- **Shopify managed install**: This uses token exchange and is our default. It has a much superior merchant UX. It is enabled if the [`unstable_newEmbeddedAuthStrategy` future flag](https://github.com/Shopify/shopify-app-template-remix/blob/main/app/shopify.server.ts#L20) is true.

If your app is embedded, you should enable the `unstable_newEmbeddedAuthStrategy` flag before migrating to RR. If your app is not embedded, please see the previous section.

Most Remix apps are unaffected by this change.

### Remove AppProxyForm

If your app does not use [AppProxyForm](https://shopify.dev/docs/api/shopify-app-remix/v3/app-proxy-components/appproxyform), you can skip this section.

If your app uses [AppProxyForm](https://shopify.dev/docs/api/shopify-app-remix/v3/app-proxy-components/appproxyform), you should switch to using lowercase `<form>`, rather than `<AppProxyForm/>`. If this change causes you issues [please provide feedback](https://community.shopify.dev/c/shopify-cli-libraries/14) so we can understand your use case.  There may be better solutions like [Customer Account Extensions](https://shopify.dev/docs/api/customer-account-ui-extensions).

A very small percent of Remix apps are affected by this change.

## Starting a new RR Shopify app

You can create a new Shopify app that uses React Router using this command:

```bash
shopify app init --template=https://github.com/Shopify/shopify-app-template-react-router
```

Please see the [CLI documentation](https://shopify.dev/docs/apps/build/cli-for-apps) for more information.

## Migrating a Remix Shopify app

If you prefer to see all the changes we've prepared 2 migration branches:

- Most apps can use the [RR App template migration branch](https://github.com/Shopify/shopify-app-template-react-router/pull/1)
- Use the [QR Code Example migration branch](https://github.com/Shopify/example-app--qr-code--remix/pull/27) if you don't have the `vite.config` file.

Detailed instructions follow below

### Adopt Vite

If your app was created after February 21st 2024, or you have already adopted Vite, you can skip this section.

If your app was created before February 21st 2024, you may need to adopt Vite. Here are some resources to follow:

- [Migrate your Remix app to Vite](https://github.com/Shopify/shopify-app-template-remix/wiki/Migrate-your-Remix-app-to-Vite) explains how to migrate a Shopify Remix app to Vite.
- [This commit](https://github.com/Shopify/example-app--qr-code--remix/pull/27/commits/831baeb2ba7a4acfc81f6ca39b2589412353cd1e) shows how to apply these changes.
- [The official docs](https://remix.run/docs/en/main/start/future-flags#adopt-the-vite-plugin) that describe this change.

### Adopt future flags

These steps are described in the [official Remix future flags guide](https://remix.run/docs/en/main/start/future-flags).

Depending on when your app was created, you may be able to skip some of these steps:

1. Remove `installGlobals`:

   `vite.config.ts`

   ```diff
   - import { installGlobals } from "@remix-run/node";
   - installGlobals({ nativeFetch: true });
   ```

   `package.json`

   ```diff
    "engines": {
   -    "node": "^18.20 || ^20.10 || >=21.0.0"
   +    "node": ">=20.10"
    },
   ```

   A [commit showing these changes](https://github.com/Shopify/shopify-app-template-react-router/pull/1/commits/2951c312135be1c308062c780842705369783eeb)

2. Update the tsconfig:

   `tsconfig.json`

   ```diff
   -  "types": ["node"]
   +  "types": ["@remix-run/node", "vite/client"]
   ```

   A [commit showing these changes](https://github.com/Shopify/shopify-app-template-react-router/pull/1/commits/86dbb68d30237c1720a591db6d105e434c1e2fe5)

3. Adopt `v3_singleFetch`:

   `vite.config.ts`

   ```diff
    remix({
       ignoredRouteFiles: ["**/.*"],
       future: {
         v3_fetcherPersist: true,
         v3_relativeSplatPath: true,
         v3_throwAbortReason: true,
         v3_lazyRouteDiscovery: true,
   +     v3_singleFetch: true,
         v3_routeConfig: true,
       },
     })
   ```

   **IMPORTANT:**
   Single fetch changes how Response headers are managed. Because Shopify app's frequently send Responses with specific headers you must make sure to always include a headers export in **every** route that calls `authenticate.admin(request)`.

   `/app/routes/**.tsx`

   ```diff
   + import { boundary } from "@shopify/shopify-app-remix/server";
   + import type { HeadersFunction } from "@remix-run/node";

    export const loader = async ({ request }: LoaderFunctionArgs) => {
      await authenticate.admin(request);
      return null;
    };

   + export const headers: HeadersFunction = (headersArgs) => {
   +   return boundary.headers(headersArgs);
   + };
   ```

   A [commit showing these changes](https://github.com/Shopify/shopify-app-template-react-router/pull/1/commits/3f41454741bfd3dee628176ff7949d239aa6e0ae)

4. If your app uses `json()` in loaders or actions you should remove that now:

   `app/routes/**/*.tsx`:

   ```diff
   - import { json } from "@remix-run/node";

   export const loader = async ({ request }) => {

   -  return json({some: "data"})
   +  return {some: "data"}
   }

   export const action = async ({ request }) => {

   -  return json({some: "data"})
   +  return {some: "data"}
   }
   ```

   Make sure to remove replace `return json(data) with `return data` in every loader or action inside `app/routes/`

5. (Optional) Update eslint config by replacing its content:

   Here is the `.eslintrc.cjs` we recommend:

   ```javascript
   /** @type {import('eslint').Linter.Config} */
   module.exports = {
     root: true,
     parserOptions: {
       ecmaVersion: 'latest',
       sourceType: 'module',
       ecmaFeatures: {
         jsx: true,
       },
     },
     env: {
       browser: true,
       commonjs: true,
       es6: true,
     },
     ignorePatterns: ['!**/.server', '!**/.client'],

     // Base config
     extends: ['eslint:recommended'],

     overrides: [
       // React
       {
         files: ['**/*.{js,jsx,ts,tsx}'],
         plugins: ['react', 'jsx-a11y'],
         extends: [
           'plugin:react/recommended',
           'plugin:react/jsx-runtime',
           'plugin:react-hooks/recommended',
           'plugin:jsx-a11y/recommended',
         ],
         settings: {
           react: {
             version: 'detect',
           },
           formComponents: ['Form'],
           linkComponents: [
             {name: 'Link', linkAttribute: 'to'},
             {name: 'NavLink', linkAttribute: 'to'},
           ],
           'import/resolver': {
             typescript: {},
           },
         },
       },

       // Typescript
       {
         files: ['**/*.{ts,tsx}'],
         plugins: ['@typescript-eslint', 'import'],
         parser: '@typescript-eslint/parser',
         settings: {
           'import/internal-regex': '^~/',
           'import/resolver': {
             node: {
               extensions: ['.ts', '.tsx'],
             },
             typescript: {
               alwaysTryTypes: true,
             },
           },
         },
         extends: [
           'plugin:@typescript-eslint/recommended',
           'plugin:import/recommended',
           'plugin:import/typescript',
         ],
       },

       // Node
       {
         files: ['.eslintrc.cjs'],
         env: {
           node: true,
         },
       },
     ],
   };
   ```

   This [commit shows these changes](https://github.com/Shopify/example-app--qr-code--remix/pull/27/commits/25ebf46de96402249b42cfd8b7ee871d819eac3f)

6. (Optional) Update the tsconfig

   Here is the tsconfig we recommend:

   ```json
   {
     "include": ["**/*.js", "**/*.jsx", "**/*.ts", "**/*.tsx"],
     "compilerOptions": {
       "lib": ["DOM", "DOM.Iterable", "ES2019"],
       "isolatedModules": true,
       "esModuleInterop": true,
       "jsx": "react-jsx",
       "moduleResolution": "node16",
       "resolveJsonModule": true,
       "target": "ES2019",
       "strict": true,
       "allowJs": true,
       "checkJs": true,
       "noImplicitAny": false,
       "forceConsistentCasingInFileNames": true,
       "baseUrl": ".",
       "paths": {
         "~/*": ["./app/*"]
       },
       "types": [
         "@shopify/app-bridge-types"
       ],
       "noEmit": true
     }
   }
   ```

### Upgrade to React Router

These steps are described in the [official upgrade from Remix guide](https://reactrouter.com/upgrading/remix).

1. Swap to React Router. First run the codemod:

   ```bash
   npx codemod remix/2/react-router/upgrade && npm install
   ```

   Make sure `app/routes.ts` is configured correctly:

   ```ts
   import { flatRoutes } from "@react-router/fs-routes";

   export default flatRoutes();
   ``` 

   Alternatively you can migrate to [declaring routes explicitly](https://reactrouter.com/start/framework/routing).

   Now update the `reactRouter()` config to remove future flags:

   `vite.config.ts`
 
   ```diff
   - reactRouter({
   -   ignoredRouteFiles: ["**/.*"],
   -   future: {
   -     v3_fetcherPersist: true,
   -     v3_relativeSplatPath: true,
   -     v3_throwAbortReason: true,
   -     v3_lazyRouteDiscovery: true,
   -     v3_singleFetch: true,
   -     v3_routeConfig: true,
   -   },
   - }),
   + reactRouter()
   ```

   A [commit showing these changes](https://github.com/Shopify/shopify-app-template-react-router/pull/1/commits/63da5e3512541e7d118885c69a3efbf614745eb7), most of which are created by the codemod.

3. Tell the Shopify CLI how to build your app.

   `shopify.web.toml`

   ```diff
   - name = "remix"
   + name = "React Router"

   [commands]
   predev = "npx prisma generate"
   - dev = "npx prisma migrate deploy && npm exec remix vite:dev"
   + dev = "npx prisma migrate deploy && npm exec react-router dev"
   ```

   A [commit showing these changes](https://github.com/Shopify/shopify-app-template-react-router/pull/1/commits/bf927499aebdc344876230bd7fdda5a188c18cda)

3. React Router can automatically generate types for your routes. Let's make sure the app is setup for that now:

   `.gitignore`

   ```diff
   + # Hide files auto-generated by react router
   + .react-router/
   ```

   `env.d.ts`

   ```diff
   - /// <reference types="@remix-run/node" />
   + /// <reference types="@react-router/node" />
   ```

   `tsconfig.json`

   ```diff
   -  "include": ["env.d.ts", "**/*.ts", "**/*.tsx"],
   +  "include": ["env.d.ts", "**/*.ts", "**/*.tsx", ".react-router/types/**/*"],
     "compilerOptions": {
   -    "types": ["@remix-run/node", "vite/client"]
   +    "types": ["@react-router/node", "vite/client"],
   +    "rootDirs": [".", "./.react-router/types"]
     }
   ```

   A [commit showing these changes](https://github.com/Shopify/shopify-app-template-react-router/pull/1/commits/f8fcae917ec3c129577bf066da4ea84893ca3156)

### Swap shopify app remix

Now that React Router is set up it's time to swap `@shopify/shopify-app-remix` for `@shopify/shopify-app-react-router`.

1. Swap dependencies:

   `package.json`

   ```diff
   - "@shopify/shopify-app-remix": "^3.7.0",
   + @shopify/shopify-app-react-router": "0.1.1",
   ```

   `app/shopify.server.ts`

   ```diff
   - import "@shopify/shopify-app-remix/adapters/node";
   - import { ApiVersion, AppDistribution, shopifyApp} from "@shopify/shopify-app-remix/server";
   + import "@shopify/shopify-app-react-router/adapters/node";
   + import { ApiVersion, AppDistribution, shopifyApp} from "@shopify/shopify-app-react-router/server";
   ```

   `app/routes/**.tsx`

   ```diff
   - import { boundary } from "@shopify/shopify-app-remix/server";
   + import { boundary } from "@shopify/shopify-app-react-router/server";
   ```

   `app/routes/auth.login/error.server.tsx`


   ```diff
   - import type { LoginError } from "@shopify/shopify-app-remix/server";
   - import { LoginErrorType } from "@shopify/shopify-app-remix/server";
   + import type { LoginError } from "@shopify/shopify-app-react-router/server";
   + import { LoginErrorType } from "@shopify/shopify-app-react-router/server";
   ```

   A [commit showing these changes](https://github.com/Shopify/shopify-app-template-react-router/pull/1/commits/8dfe31833fbf2ec92b059628c546bfb71d8a9d59)

2. The React Router package uses App Bridge and Polaris Web Components, rather than Polaris React. Let's configure App Bridge and Polaris Web Components:

   `app/routes/app.tsx`

   ```diff
   - import polarisStyles from "@shopify/polaris/build/esm/styles.css?url";
   - export const links = () => [{ rel: "stylesheet", href: polarisStyles }];

   - <AppProvider isEmbeddedApp apiKey={apiKey}>
   + <AppProvider embedded apiKey={apiKey}>
   ```

   Make sure to include any custom code you added to `app.tsx` like `NavMenu` items.

   `app/routes/auth.login/route.tsx`

   ```diff
   import {
   - AppProvider as PolarisAppProvider,
     Button,
     Card,
     FormLayout,
     Page,
     Text,
     TextField,
   } from "@shopify/polaris";
   - import polarisTranslations from "@shopify/polaris/locales/en.json";
   - import polarisStyles from "@shopify/polaris/build/esm/styles.css?url";
   + import { AppProvider } from "@shopify/shopify-app-react-router/react";

   - export const links = () => [{ rel: "stylesheet", href: polarisStyles }];

   export const loader = async ({ request }: LoaderFunctionArgs) => {
     const errors = loginErrorMessage(await login(request));
   -  return { errors, polarisTranslations };
   +  return { errors };
   };

   export default function Auth() {
     return (
   -   <PolarisAppProvider i18n={loaderData.polarisTranslations}>
   +   <AppProvider embedded={false}>
      
   -   </PolarisAppProvider>
   +   </AppProvider>
    );
   }
   ```

   `package.json`

   ```diff
   "dependencies": {
   + "@shopify/app-bridge-ui-types": "^0.1.1",
   },
   ```

   A [commit that shows these changes](https://github.com/Shopify/shopify-app-template-react-router/pull/1/commits/0dbed2e1162f732b18e1ac8b46ebea7d7eaa7e95)

### Upgrade your UI to Polaris Web Components

You are ready to upgrade your UI to Polaris Web Components. 

1. Update the login route:

   `app/routes/auth.login/route.tsx`:

   ```diff
   - import {
   -  Button,
   -  Card,
   -  FormLayout,
   -  Page,
   -  Text,
   -  TextField,
   - } from "@shopify/polaris";

   export default function Auth() {
     const loaderData = useLoaderData<typeof loader>();
     const actionData = useActionData<typeof action>();
     const [shop, setShop] = useState("");
     const { errors } = actionData || loaderData;

     return (
       <AppProvider embedded={false}>
   -     <Page>Add commentMore actions
   -       <Card>
   -         <Form method="post">
   -           <FormLayout>
   -             <Text variant="headingMd" as="h2">
   -               Log in
   -             </Text>
   -             <TextField
   -               type="text"
   -               name="shop"
   -               label="Shop domain"
   -               helpText="example.myshopify.com"
   -               value={shop}
   -               onChange={setShop}
   -               autoComplete="on"
   -               error={errors.shop}
   -             />
   -             <Button submit>Log in</Button>
   -           </FormLayout>
   -         </Form>
   -       </Card>
   -     </Page>
   +     <s-page>
   +       <Form method="post">
   +         <s-section heading="Log in">
   +           <s-text-field
   +             type="text"
   +             name="shop"
   +             label="Shop domain"
   +             helpText="example.myshopify.com"
   +             value={shop}
   +             onChange={setShop}
   +             autoComplete="on"
   +             error={errors.shop}
   +           ></s-text-field>
   +           <s-button submit>Log in</s-button>
   +         </s-section>
   +       </Form>
   +     </s-page>
       </AppProvider>
     )
   }
   ```

2. Add types for Polaris Web Components:

   `.eslintrc.cjs`:

   ```diff
   + rules: {
   +   "react/no-unknown-property": ["error", { ignore: ["variant"] }],
   + }   
   ```

   `tsconfig.json`:

   ```diff
   -   "types": ["@react-router/node", "vite/client"],
   +   "types": ["@react-router/node", "vite/client", "@shopify/app-bridge-ui-types"],
   ```

   `package.json`:

   ```diff
   "devDependencies": {
   +  "@shopify/app-bridge-ui-types": "^0.2.1",
   ```
   
With common changes done, you should upgrade your custom UI from Polaris React to Polaris Web components. Some resource to help:

- [Polaris web components](https://shopify.dev/docs/api/app-home/using-polaris-components#custom-layout)
- [Upgrading the QR Code example app](https://github.com/Shopify/example-app--qr-code--remix/pull/27/commits/bead872ca8c2d95a685b0682e74bdffec3955fc5) from Polaris React to Polaris Web Components.
- [Upgrading the App template](https://github.com/Shopify/shopify-app-template-react-router/pull/1/commits/1780dd67073738754a430f627022222d77524dbf) from Polaris React to Polaris Web Components.

We encourage you to migrate to Polaris web components. Doing so will save you maintenance overhead in the long run as you'll be on an evergreen component library.

If you prefer a gradual migration please see [this guide](https://github.com/Shopify/shopify-app-template-react-router/wiki/Using-both-Polaris-web-components--Polaris-React) on using both Polaris React and Polaris web components.  Note that this is suboptimal as it mixes different design versions and forces users to download both Polaris React and Polaris Web Components.
