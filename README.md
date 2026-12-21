# React Native + Jest (`reactnative-with-jestjs`)

Projeto de estudo de testes unitários com Jest em um app React Native
(bare, sem Expo): classes TypeScript simples em `src/class` e uma suíte por
matcher do Jest em `src/__tests__` (`toBe`, `toEqual`, `toContain`,
`toThrow`, `arrayContaining`, etc.). O app em si é o template mínimo
(`App.tsx` com um texto) — o foco são os testes.

## Stack

- React Native 0.89 / React 19 / TypeScript 5.9
- Jest 30 (`@react-native/jest-preset`, `babel-jest`)
- Babel (`@react-native/babel-preset`), Metro (`@react-native/metro-config`)
- ESLint 8 (`@react-native/eslint-config`), Prettier 3

## Como rodar

Pré-requisitos: Node.js atual (validado com Node 24). Para rodar o app no
aparelho/emulador é preciso o ambiente nativo React Native
(Android Studio/JDK ou Xcode/CocoaPods).

```bash
npm install
npm test           # suíte Jest (13 arquivos, 25 testes)
npm start          # Metro bundler
npm run android    # ou: npm run ios
```

## Scripts

| Script | O que faz |
| --- | --- |
| `npm test` | Jest (`src/__tests__`) |
| `npm run typecheck` | `tsc --noEmit` |
| `npm start` | Metro bundler |
| `npm run android` / `ios` | Build + run nativo |
| `npm run lint` | ESLint |

## Estrutura

```
App.tsx / index.js       # app mínimo (template RN)
src/
  class/                 # Division, MathOperations, GradeChecker, Names,
                         # Person/PersonFactory/PersonId, Product
  __tests__/             # 13 suítes, uma por matcher do Jest
android/ ios/            # projetos nativos (template da época do RN 0.73)
jest.config.js           # preset @react-native/jest-preset, roots em src
babel.config.js / metro.config.js / tsconfig.json
```

## Status

Projeto de estudo, atualizado em 2026-12-21 no lado JS/TS:
RN 0.73 → 0.89, React 18 → 19, Jest 29 → 30 (preset novo
`@react-native/jest-preset`), TypeScript 5.0 → 5.9, Prettier 2 → 3;
`react-test-renderer` removido (não era usado). Um teste que assertava
sobre a classe em vez do array (`toContainAndNot`) foi corrigido.
Validado com `npm test` (25/25) e `npm run typecheck`.
**Atenção:** as pastas nativas `android/` e `ios/` continuam as do
template RN 0.73 e não foram regeneradas/validadas (sem JDK/Xcode no
ambiente de atualização) — para rodar o app, regenere o projeto nativo
com o template do RN 0.89 ou use o Upgrade Helper do React Native.
Lockfile: `package-lock.json` (npm); `yarn.lock` legado removido.
