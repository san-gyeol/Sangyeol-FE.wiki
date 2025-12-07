### API

#### 아키텍처 구조

API는 **RESTful API 주소 구조와 일치하는 폴더 구조**를 따릅니다:

```
src/api/
├── _instances/                      # HTTP 클라이언트 인스턴스
│   ├── authenticatedApi/            # 인증이 필요한 API 클라이언트
│   │   └── index.ts                 # authenticatedApi 인스턴스 정의
│   └── publicApi/                   # 공개 API 클라이언트
│       └── index.ts                 # publicApi 인스턴스 정의
└── v1/                              # API 버전별 엔드포인트
    ├── bases/                       # /api/v1/bases
    │   ├── index.ts                 # GET /api/v1/bases
    │   └── [mountainId]/
    │       └── details/
    │           └── index.ts         # GET /api/v1/bases/:mountainId/details
    ├── bookmarks/                   # /api/v1/bookmarks
    │   ├── index.ts                 # GET, POST /api/v1/bookmarks
    │   └── [courseId]/
    │       └── index.ts             # DELETE /api/v1/bookmarks/:courseId
    ├── facilities/                  # /api/v1/facilities
    │   └── index.ts                 # GET /api/v1/facilities
    ├── mountains/                   # /api/v1/mountains
    │   └── [mountainId]/
    │       └── courses/
    │           └── index.ts         # GET /api/v1/mountains/:mountainId/courses
    ├── oauth/
    │   └── kakao/                   # /api/v1/oauth/kakao
    │       └── index.ts             # GET /api/v1/oauth/kakao/login
    └── pathways/                    # /api/v1/pathways
        └── index.ts                 # GET /api/v1/pathways
```

#### 폴더 구조 설계 철학

**RESTful API 주소와 폴더 구조 일치**

- 폴더 구조가 실제 API 엔드포인트 구조와 정확히 일치합니다.
- 이를 통해 동일한 리소스에 대한 다른 HTTP 메서드 작업들을 한 곳에서 관리할 수 있습니다.
- 예: `/api/v1/bookmarks`의 GET, POST, DELETE 메서드가 모두 `bookmarks/` 폴더에서 관리됩니다.

**장점:**

1. **직관적 탐색**: API 주소를 보면 바로 어느 폴더에 있는지 알 수 있습니다.
2. **관심사 집중**: 동일한 리소스의 CRUD 작업이 한 곳에 모여있어 유지보수가 용이합니다.
3. **RESTful 설계 강제**: 폴더 구조 자체가 RESTful 원칙을 따르도록 유도합니다.

#### 기본 규칙

- API는 `src/api` 폴더에 위치해야 합니다.
- 버전별 관리를 위해 `v1/`, `v2/` 등의 폴더를 사용합니다.
- **폴더 구조는 RESTful API 주소 구조와 정확히 일치**해야 합니다.
- HTTP 클라이언트는 인증 여부에 따라 `publicApi`와 `authenticatedApi`로 분리합니다.
- 각 API 파일은 `index.ts`로 작성하고, `export`로 함수들을 내보냅니다.
- Next.js 스타일의 동적 라우팅 형식을 사용합니다. (`[mountainId]`, `[courseId]`)
- 동일한 리소스에 대한 모든 HTTP 메서드는 같은 폴더에서 관리합니다.

#### HTTP 클라이언트 설정

##### publicApi - 공개 API 클라이언트

```typescript
const publicApi = axios.create({
  baseURL: `${process.env.NEXT_PUBLIC_BASE_URL}`?.replace(/\/$/, ""),
  timeout: 5000,
  headers: {
    "Content-Type": "application/json",
    Accept: "*/*",
    "ngrok-skip-browser-warning": "true", // 개발환경에서만
  },
});
```

##### authenticatedApi - 인증 API 클라이언트

```typescript
const authenticatedApi = axios.create({
  baseURL: process.env.NEXT_PUBLIC_BASE_URL?.replace(/\/$/, ""),
  timeout: 5000,
  // 동일한 헤더 설정
});

// 요청 인터셉터: Bearer 토큰 자동 추가
authenticatedApi.interceptors.request.use(async (config) => {
  // StackLink 프리뷰에서 무한 대기 (fallback 표시용)
  if (isInStackFrame()) {
    await new Promise((resolve) => setTimeout(resolve, 99999));
  }

  const token = localStorage.getItem("accessToken");
  if (token) config.headers["Authorization"] = `Bearer ${token}`;
  return config;
});
```

#### API 함수 작성 규칙

##### 기본 패턴

```typescript
// 1. API 경로 상수 정의 (UPPER_SNAKE_CASE)
export const RESOURCE_API_PATH = "api/v1/resource";
export const RESOURCE_DETAIL_API_PATH = (id: string) => `api/v1/resource/${id}`;

// 2. 응답 타입 정의
interface GetResourceApiResponse {
  data: ResourceType[];
}

// 3. API 함수 정의 (get/post/patch/delete + 리소스명 + Api)
export const getResourceApi = async (param: string) => {
  const response = await authenticatedApi<GetResourceApiResponse>({
    method: "get",
    url: RESOURCE_API_PATH,
    params: { param },
  });
  return response.data;
};

export const postResourceApi = async (data: CreateResourceData) => {
  const response = await authenticatedApi({
    method: "post",
    url: RESOURCE_API_PATH,
    data,
  });
  return response.data;
};

export const deleteResourceApi = async (id: string) => {
  const response = await authenticatedApi({
    method: "delete",
    url: RESOURCE_DETAIL_API_PATH(id),
  });
  return response.data;
};
```

##### 실제 예시 - 북마크 API

```typescript
// 경로 상수
export const BOOKMARK_API_PATH = "api/v1/bookmarks";
export const DELETE_BOOKMARK_API_PATH = (courseId: string) =>
  `api/v1/bookmarks/${courseId}`;

// 응답 타입
interface GetBookmarksApiResponse {
  bookmarks: BookmarkType[];
}

// CRUD 함수들
export const getBookmarksApi = async () => {
  const response = await authenticatedApi<GetBookmarksApiResponse>({
    method: "get",
    url: BOOKMARK_API_PATH,
  });
  return response.bookmarks;
};

export const postBookmarkApi = async (courseId: string) => {
  const response = await authenticatedApi({
    method: "post",
    url: BOOKMARK_API_PATH,
    data: { courseId },
  });
  return response.data;
};

export const deleteBookmarkApi = async (courseId: string) => {
  const response = await authenticatedApi({
    method: "delete",
    url: DELETE_BOOKMARK_API_PATH(courseId),
  });
  return response.data;
};
```

#### RESTful API 규칙

##### URL 패턴

- **리소스 중심**: `/bases`, `/bookmarks`, `/facilities`
- **복수형 명사 사용**: `mountains` (O), `mountain` (X)
- **계층적 구조**: `/mountains/:id/courses`
- **쿼리 파라미터**: 필터링에 활용 (`?mountainId=1`)

```typescript
// ✅ 올바른 RESTful URL 패턴
GET    /api/v1/bases?mountainId=:id               # 베이스캠프 목록
GET    /api/v1/bases/:mountainId/details          # 베이스캠프 상세정보
GET    /api/v1/bookmarks                          # 북마크 목록
POST   /api/v1/bookmarks                          # 북마크 추가
DELETE /api/v1/bookmarks/:courseId                # 북마크 삭제
GET    /api/v1/mountains/:mountainId/courses      # 산별 코스 목록

// ❌ 잘못된 패턴
GET    /api/v1/getBookmarks                       # 동사 사용 금지
POST   /api/v1/bookmark/create                    # 단수형 + create 금지
DELETE /api/v1/deleteBookmark/:id                 # 동사 사용 금지
```

##### HTTP 메서드 활용

- **GET**: 조회 (`getResourceApi`)
- **POST**: 생성 (`postResourceApi`)
- **PATCH**: 부분 수정 (`patchResourceApi`)
- **DELETE**: 삭제 (`deleteResourceApi`)

#### 명명 규칙

##### 파일 및 폴더명

- **폴더명**: kebab-case (`oauth/kakao`, `mountains/[mountainId]`)
- **파일명**: camelCase (`index.ts`)

##### 함수 및 상수명

```typescript
// 함수명: HTTP메서드 + 리소스명 + Api
export const getBookmarksApi = async () => {};
export const postBookmarkApi = async () => {};
export const patchUserProfileApi = async () => {};
export const deleteBookmarkApi = async () => {};

// 상수명: UPPER_SNAKE_CASE + _API_PATH postfix
export const BOOKMARK_API_PATH = "api/v1/bookmarks";
export const DELETE_BOOKMARK_API_PATH = (courseId: string) => `api/v1/bookmarks/${courseId}`;
export const USER_PROFILE_API_PATH = (userId: string) => `api/v1/users/${userId}`;
export const MOUNTAIN_COURSES_API_PATH = (mountainId: string) => `api/v1/mountains/${mountainId}/courses`;

// 타입명: PascalCase + 명확한 postfix
interface GetBookmarksApiResponse {}
interface PostBookmarkApiRequest {}
type CourseDifficulty = "EASY" | "NORMAL" | "HARD";
```

#### TypeScript 타입 정의

##### 기본 타입 패턴

```typescript
// 좌표 타입
export type Coordinate = [number, number];

// 유니온 타입 (영문 사용)
export type CourseDifficulty = "EASY" | "NORMAL" | "HARD";

// 인터페이스 (명확한 postfix)
export interface BaseMarker {
  baseId: string;
  name: string;
  coordinate: Coordinate;
}

// API 응답 인터페이스
interface GetBasesApiResponse {
  mountainId: string;
  bases: BaseMarker[];
}

// API 요청 인터페이스
interface PostBookmarkApiRequest {
  courseId: string;
}
```

##### 응답 타입 일관성

- 모든 API 응답에 대해 인터페이스 정의
- `Response`, `Request` postfix 명확히 구분
- 중첩된 객체도 별도 인터페이스로 분리

#### 인증 처리

##### 토큰 관리

```typescript
// 자동 Authorization 헤더 추가
const token = localStorage.getItem("accessToken");
if (token) {
  config.headers["Authorization"] = `Bearer ${token}`;
}
```

##### API 클라이언트 선택

```typescript
// ✅ 인증이 필요한 API
export const getUserProfileApi = async () => {
  return await authenticatedApi({
    method: "get",
    url: USER_PROFILE_API_PATH,
  });
};

// ✅ 공개 API
export const getPublicMountainsApi = async () => {
  return await publicApi({
    method: "get",
    url: MOUNTAINS_API_PATH,
  });
};
```

#### React Query 통합

##### 쿼리 훅 패턴

```typescript
const useResourceQuery = ({ param }: UseResourceQueryProps) => {
  return useSuspenseQuery({
    queryKey: [RESOURCE_API_PATH(param)],
    queryFn: () => getResourceApi(param),
    staleTime: 1000 * 60 * 5, // 5분
    gcTime: 1000 * 60 * 60, // 1시간
  });
};
```

##### 뮤테이션 훅 패턴

```typescript
const useResourceMutation = () => {
  const queryClient = useQueryClient();
  return useMutation({
    mutationKey: [RESOURCE_API_PATH],
    mutationFn: postResourceApi,
    onSuccess: () => {
      // 관련 쿼리 무효화
      queryClient.invalidateQueries({ queryKey: [RESOURCE_API_PATH] });
    },
  });
};
```

#### 에러 처리 (권장사항)

##### 기본 에러 타입 정의

```typescript
interface ApiError {
  code: string;
  message: string;
  details?: Record<string, any>;
}

// HTTP 상태 코드별 처리
authenticatedApi.interceptors.response.use(
  (response) => response.data,
  async (error) => {
    if (error.response?.status === 401) {
      // 토큰 만료 처리
      localStorage.removeItem("accessToken");
      // 로그인 페이지로 리다이렉트
    }
    return Promise.reject(error);
  }
);
```