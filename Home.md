## Сборка проекта для production сервера
1. Создаем папку `kstt-build`
2. Собираем **frontend**:  
```bash
сd ui-kstt
npm run build
```
- frontend собирается в корневую папку проекта `public` (в дальнейшем используется сервером как статика)  
3. Переносим папку `public` в `kstt-build`  
4. Собираем **backend**:    
```bash
сd ..
npm run build
```
- backend собирается в корневую папку проекта `dist`  
5. Переносим папку `dist` в `kstt-build`  
6. Переносим (из корня приложения) следующие файлы в `kstt-build`:
- `.env.production`
- `package.json`
- `tsconfig.build.json`
- `tsconfig.json`  
7. Переходим в папку `kstt-build` и делаем `npm i --only=prod`  
8. Финальная структура приложения:  
```bash
    kstt-build/                 # Папка с проектом
              dist/             # Backend
              node-modules/
              public/           # Frontend
              .env.production   # Конфигурации
              package.json
              tsconfig.build.json
              tsconfig.json
```