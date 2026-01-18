# prisma 導入

`tsconfig.json` の初期化ができていない場合は、以下を行う

```bash
npm install typescript tsx @types/node --save-dev
npx tsc --init
```

prisma のパッケージ追加

```bash
npm install prisma --save-dev
npm install @prisma/client @prisma/adapter-pg
```

必要であれば、`tsconfig.json`を以下のように修正する
```json
{
  "compilerOptions": {
    "module": "ESNext",
    "moduleResolution": "node",
    "target": "ES2023",
    "strict": true,
    "esModuleInterop": true,
    "ignoreDeprecations": "6.0"
  }
}
```

prisma の初期化

- `prisma.config.ts`, `prisma\schema.prisma` が生成される

```bash
npx prisma init --datasource-provider postgresql --output ../generated/prisma
```
