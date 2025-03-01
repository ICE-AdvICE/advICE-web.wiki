## **⚠️** 기존 레이어별 패키지 구조의 단점
기존 레이어별 패키지 구조
<pre><code>icebreaker
├── apis/
│   ├── codingzone-api.js
│   ├── index.js
│   ├── index2.js
├── components/
│   ├── BlogForm.js
│   ├── Card.js
│   ├── czCard.js
│   ├── Footer.js
│   ├── NavBar.js
│   ├── Pagination.js
│   ├── ToastEditor.js
├── Modals/
│   ├── findpassword.js
│   ├── LoginForm.js
│   ├── modules.css
│   ├── Mypage.js
│   ├── Newpassword.js
│   ├── signupForm.js
│   ├── signupinfo.js
├── pages/
│   ├── Article/
│   │   ├── ArticleMain.js
│   │   ├── CreatePage.js
│   │   ├── EditPage.js
│   │   ├── ShowPage.js
│   ├── Coding-zone/
│   │   ├── CodingZoneAttendanceAssistant.js
│   │   ├── CodingZoneAttendanceManager.js
│   │   ├── CodingZoneMain.js
│   │   ├── CodingZonemMyAssistant.js
│   │   ├── CodingZoneRegist.js
│   │   ├── InQuiryModal.js
│   ├── css/
│   │   ├── ArticlePage
│   │   │   ├── ArticleMain.css
│   │   │   ├── BlogForm.css
│   │   │   ├── CreatePage.css
│   │   │   ├── ShowPage.css
│   │   ├── codingzone
│   │   │   ├── CodingClassRegist.css
│   │   │   ├── Codingzone_all_attendance.css
│   │   │   ├── Codingzone_attend.css
│   │   │   ├── Codingzone_manager.css
│   │   │   ├── Codingzone-main.css
│   │   │   ├── InquiryModa.module.css
│   │   ├── Main.bar
│   │   │   ├── Footer.css
│   │   │   ├── MainPage.css
│   │   │   ├── NavBar.css
│   │   ├── AuthHandle.css
│   ├── Main/
│   │   ├── MainPage.js
│   ├── AuthHandle.js
│   ├── HomePage.js
│   ├── ToastViewer.jss
│   ├── App.css
│   ├── App.js
│   ├── App.test.js
│   ├── index.css
│   ├── index.js
│   ├── logo.svg
│   ├── MyModal.js
│   ├── MyModal.module.css
│   ├── reportWebVital.js
		

			</code></pre>
기존에는 프론트엔드 디자인 패턴에 대한 이해 없이 프로젝트를 구성하다 보니, API 관련 코드는 apis/ 디렉터리 내 한 파일에 모아두었고, ArticleMain.js와 CodingZone 관련 코드들도 섹터별로 구분하지 않고 하나의 파일에 관련된 기능을 모두 담았습니다.

* 같은 레이어에 속한 파일들이 도메인별(익명 게시판, 코딩존 등)로 섞여 있어 관련 파일을 찾기가 어려웠습니다.
* 컴포넌트, 모달, 페이지 등 역할이 다른 요소들이 각각의 폴더에 위치하면서, 특정 기능을 추가하거나 수정할 때 여러 곳을 탐색해야 했습니다.
* CSS 파일도 특정 기능과 관련된 컴포넌트와 분리되어 있어, 스타일 변경 시 영향 범위를 파악하기 어려웠습니다.

한마디로 관리가 어려운 상태였습니다. 

***
## # **🆕** 새롭게 도입한 도메인별 패키지 구조
프로젝트의 아키텍처 패턴을 고민하면서 MVC, MVVM, FSD(Feature-Sliced Design) 세 가지를 비교했습니다. 기존의 MVC나 MVVM 패턴도 각각의 장점이 있지만, 최근 FSD 아키텍처가 점점 주목받고 있으며, 대규모 프로젝트에서도 유지보수성과 확장성을 높이는 데 적합하다고 판단하여 선택했습니다.

FSD(Feature-Sliced Design) 아키텍처는 기능 단위(Feature-based)로 코드를 구조화하는 패턴으로, 관련된 데이터 모델, UI, API 등을 한 곳에서 관리할 수 있어 모듈화가 뛰어나고, 유지보수가 용이합니다. 또한, 역할별이 아닌 도메인 중심의 구조를 가짐으로써 기능 확장과 협업이 수월해지는 장점이 있습니다.

이러한 이유로 FSD 아키텍처를 적용하게 되었으며, 이를 통해 프로젝트의 구조를 체계적으로 정리하고, 유지보수성을 높이는 것을 목표로 했습니다.
<pre><code> 
├── app/
│   ├── assets/
│   │   ├── logo.svg
│   │   ├── (png파일들)
│   ├── styles/
│   │   ├── App.css
│   │   ├── index.css
│   ├── App.js
│   ├── App.test.js
│   ├── index.js  
│   └── reportWebVitals.js
├── entities/
│   ├── user/
│   │   ├── model/
│   │   │   └── userSlice.js
│   │   ├── ui/
│   │   │   └── UserProfile.jsx
│   │   └── api/
│   │       └── userApi.js
│   ├── post/
│   │   ├── model/
│   │   │   └── postSlice.js
│   │   ├── ui/
│   │   │   └── PostList.jsx
│   │   └── api/
│   │       └── postApi.js
│   └── comment/
│   │   ├── model/
│   │   │   └── commentSlice.js
│   │   ├── ui/
│   │   │   └── CommentList.jsx
│   ├── api/
│   │   ├── UserApi.js
│   │   ├── ArticleApi.js
│   │   ├── CodingZone.js
│   │   │   ├── StudentApi.js
│   │   │   ├── AdminApi.js
├── features/ 
│   ├── auth/
│   │   ├── components/
│   │   │   ├── LoginForm.jsx
│   │   │   ├── SignupForm.jsx
│   │   │   ├── SignupInfoForm.jsx
│   │   │   └── FindPasswordForm.jsx
│   │   ├── AuthHandle.jsx
│   │   ├── authSlice.js
│   │   └── api
│   │   │   ├── authApi.js
│   ├── BlogForm/
│   │   ├── BlogForm.jsx
│   │   └── BlogForm.module.css						
│   ├── mypage/
│   │   ├── components/
│   │   │   └── MypageForm.jsx
│   │   ├── mypageSlice.js
│   │   └── mypageApi.js
│   ├── codingZone/
│   │   ├── codingZoneSlice.js
│   │   └── codingZoneApi.js
│   ├── api/
│   │   ├── ArticleApi.js
│   │   ├── codingzoneApi.js
│   │   ├── Admin.js
│   │   │   ├── UserApi.js
│   │   │   ├── CommentsApi.js
│   │   │   ├── Codingzone
│   │   │   │   ├── ClassApi.js
│   │   │   │   ├── AttendanceApi.js
│   │   │   │   ├── AuthApi.js
│   │   │   │   ├── InquiryApi.js
├── pages/
│   ├── css/
│   │   ├── HomePage/
│   │   │   ├── HomePage.css
│   │   ├── ArticlePage/
│   │   │   ├── CreatePage.css
│   │   │   ├── ArticleMain.css
│   │   │   ├── EditPage.css
│   │   │   └── ShowPage.css
│   │   ├── CodingZonePage/
│   │   │   ├── CodingMain.css
│   │   │   ├── CodingClassRegist.css
│   │   │   ├── CodingzoneAllAttend.module.css
│   │   │   ├── CodingzoneAttendance.module.css
│   │   │   ├── CodingzoneManager.module.css
│   │       └── InquiryModal.module.css	
│   ├── MainPage/
│   │   ├── MainPage.js
│   ├── ArticlePage/
│   │   ├── ArticleMain.js	
│   │   ├── components/
│   │   │   ├── CreatePage.js
│   │   │   ├── EditPage.js
│   │   │   ├── ShowPage.js
│   ├── CodingZonePage/
│   │   ├── CodingMain.js	
│   │   ├── components/
│   │   │   ├── CodingClassRegist.js			
│   │   │   ├── CodingzoneAllAttend.js		
│   │   │   ├── CodingzoneAttendance.js	
│   │   │   ├── CodingzoneManager.js		
│   │   │   └── InquiryModal.js	
│   ├── AuTHPage/
├── widgets/
│   ├── layout/
│   │    ├── Header/
│   │    │       ├── Header.js
│   │    │       └── Header.css
│   │    ├── Footer/
│   │    │       ├── Footer.js
│   │    │       └── Footer.css
│   │    ├── Pagination/
│   │    │       ├── Pagination.js
│   │    │       └── Pagination.css
│   │    ├── Card/
│   │    │       ├── Card.js
│   │    │       └── Card.css
│   │    ├── czCard/
│   │    │       ├── czCard.js
│   │    │       └── czCard.css
│   │    ├── ToastEditor/
│   │    │       ├── ToastEditor.js
│   │    │       └── ToastEditor.css
├── shared/
│   ├── api/
│   │   ├── AuthApi.js/
│   │   ├── EmailApi.js/
│   ├── components/
│   │   ├── Modal/
│   │   │   ├── MyModal.jsx
│   │   │   └── MyModal.module.css
│   ├── hooks/   
│   │   └── useAuth.js
│   ├── utils/
│   │   ├── handleApiResponse.js
│   │   └── ... (유틸리티 함수)
│   │
├── context/
│   └── AuthContext.jsx
└── ... (기타 파일)
			</code></pre>
주요 변경 사항

   1. 도메인 중심 구조 적용 – 기존에는 같은 레이어 내에서 다양한 도메인(익명 게시판, 코딩존 등)이 혼재되어 있었으나, FSD 아키텍처를 적용하여 각 기능(feature)별로 폴더를 구성하여 코드 탐색과 관리가 용이하도록 변경했습니다.
   2. 역할별 폴더 정리 및 재사용성 강화 – entities/, features/, widgets/, shared/ 등의 폴더를 도입하여 도메인과 역할(데이터 모델, UI, API 등)을 명확하게 분리하였으며, 재사용 가능한 컴포넌트와 API를 따로 관리할 수 있도록 구조화했습니다.
   3. 스타일 및 공통 모듈 개선 – 스타일 파일을 styles/와 각 도메인 내 module.css로 정리하여 스타일 충돌을 방지하고, shared/ 폴더를 활용하여 공통 API, 유틸리티 함수, 훅(Hooks) 등을 중앙에서 관리하도록 개선했습니다.

***
## **✅** 결론
FSD 아키텍처 적용을 통해 도메인별 구조화, 코드 재사용성 강화, 유지보수성 개선을 이루었습니다. 🚀
