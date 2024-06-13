### Back-End 패키지 구조 예시

```jsx
src
	/ config
		/ ExceptionConfig
		/ SecurityConfig
		/ WebConfig
		/ SwaggerConfig
	/ service별 패키지(ex: category)
			/ controller
			/ service
			/ repository
			/ aggregate
			/ dto

	/ admin
		/ controller
			/ adminController
		/ repository
			/ adminRepository
		/ service
			/ adminService
		/ aggregate
			/ adminVO (adminVO or ResponseAdmin, RequestAdmin)
			/ admin(Entity)
			/ Enum.class
		/ dto
			/ adminDTO

```

### Front-End 디렉토리 구조

```jsx
📂 public
├─ 📂 Favicon.ico
📂 src
├─ 📂 assets
│  ├─ 📂 css
│  └─ 📂 icon
├─ 📂 components
│  └─ 📂 category별 폴더
│     └─ 📄 .vue 파일 // Login.Vue 파일 등
├─ 📄 App.vue
├─ 📄 main.js
├─ 📂 view
│  └─ 📂 category별 폴더
│     └─ 📄 .vue 파일
└─ 📂 router
   └─ 📄 index.js

view는 보류 추후 refactor과정에서 해결
```

```java
📂 public
├─ 📂 Favicon.ico
📂 src
├─ 📂 assets
│  ├─ 📂 css
│  └─ 📂 icon
├─ 📂 components
│  └─ 📂 category별 폴더
│     └─ 📄 .vue 파일 // Login.Vue 파일 등
├─ 📄 App.vue
├─ 📄 main.js
├─ 📂 view
│  └─ 📂 category별 폴더
│     └─ 📄 .vue 파일
└─ 📂 router
   └─ 📄 index.js
```