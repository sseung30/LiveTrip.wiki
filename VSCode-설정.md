## 1. extension 설치
- `Tailwind CSS IntelliSense`
- `Prettier - Code formatter`
- `ESLint`

## 2. 환경설정

 **VSCode** ->  Ctrl + Shift + P (Mac: cmd + Shift + P) -> Preferences: Open Setting(JSON) 클릭

-> **{ } 하단에 붙여넣기**
```json
"javascript.preferences.importModuleSpecifier": "non-relative",
"editor.defaultFormatter": "esbenp.prettier-vscode",
"eslint.format.enable": true,
"editor.codeActionsOnSave": {
  "source.fixAll.eslint": true
}
 "source.organizeImports": "never"
```
> [!NOTE]
> 1. import시 별칭 '@'으로 지정된 경로를 가져오는 설정
> 2. 기본 포매터 prettier로 설정
> 3. eslint 포맷팅 허용
> 3. 저장시 prettier 포맷팅 설정
> 4. 저장시 eslint fix 실행
> 5. vscode 기본 import 정렬 off



