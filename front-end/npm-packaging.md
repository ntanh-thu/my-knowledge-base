Cách phổ biến nhất là đóng gói React thành component library/package bằng Vite.
1. Tạo project package
npm create vite@latest my-ui-package -- --template react-ts
cd my-ui-package
npm install

2. Tạo file export chính
src/index.ts
export { Button } from "./components/Button";

Ví dụ:
// src/components/Button.tsx
export function Button() {
  return <button>Hello</button>;
}

3. Config build library
vite.config.ts
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import { resolve } from "path";

export default defineConfig({
  plugins: [react()],
  build: {
    lib: {
      entry: resolve(__dirname, "src/index.ts"),
      name: "MyUiPackage",
      fileName: "index",
      formats: ["es", "cjs"],
    },
    rollupOptions: {
      external: ["react", "react-dom"],
    },
  },
});

Vite có hỗ trợ Library Mode để build thư viện JS/React. vitejs
4. Sửa package.json
{
  "name": "my-ui-package",
  "version": "1.0.0",
  "main": "dist/index.cjs",
  "module": "dist/index.js",
  "files": ["dist"],
  "peerDependencies": {
    "react": "^18 || ^19",
    "react-dom": "^18 || ^19"
  },
  "scripts": {
    "build": "vite build"
  }
}

package.json là file mô tả package để npm hiểu và publish/install được. npm Docs
5. Build package
npm run build

6. Test local trong project khác
npm pack

Sau đó qua project React khác:
npm install ../my-ui-package/my-ui-package-1.0.0.tgz

Dùng:
import { Button } from "my-ui-package";

function App() {
  return <Button />;
}

Lưu ý quan trọng: react và react-dom nên để trong peerDependencies, không bundle chung vào package.