- 문제 상황
  - fetch api 옵션 설정 부분에 토큰 유무에 따른 header 옵션을 중복으로 처리하고 있었습니다. 만약 header 옵션에 속성을 변경해야하는 상황이 발생한다면 모든  fetch api  함수의 옵션을  수정해줘야하는 상황이 발생합니다.

```tsx
export const getTodos = async (): Promise<TodoItem[]> => {
  try {
    const response = await fetch(TODO_BASE_URL, {
      method: 'get',
      headers: { authorization: `Bearer ${getToken()}` },
    });
    ...
  } catch (error: any) { ... }
};

export const createTodo = async (todo: string): Promise<void> => {
  try {
    const response = await fetch(TODO_BASE_URL, {
      method: 'post',
      headers: {
        authorization: `Bearer ${getToken()}`,
        'Content-type': 'application/json',
      },
      body: JSON.stringify({ todo }),
    });
    ...
  } catch (error: any) { ... }
};

export const updateTodo = async (
  todoId: number,
  todoText: string,
  isCompleted: boolean
): Promise<void> => {
  try {
    const response = await fetch(`${TODO_BASE_URL}/${todoId}`, {
      method: 'put',
      headers: {
        authorization: `Bearer ${getToken()}`,
        'Content-type': 'application/json',
      },
      body: JSON.stringify({
        todo: todoText,
        isCompleted,
      }),
    });
        ...
  } catch (error: any) { ... }
};
export const getTodos = async (): Promise<TodoItem[]> => {
  try {
    const response = await fetch(TODO_BASE_URL, {
      method: 'get',
      headers: { authorization: `Bearer ${getToken()}` },
    });
    ...
  } catch (error: any) { ... }
};

export const createTodo = async (todo: string): Promise<void> => {
  try {
    const response = await fetch(TODO_BASE_URL, {
      method: 'post',
      headers: {
        authorization: `Bearer ${getToken()}`,
        'Content-type': 'application/json',
      },
      body: JSON.stringify({ todo }),
    });
    ...
  } catch (error: any) { ... }
};

export const updateTodo = async (
  todoId: number,
  todoText: string,
  isCompleted: boolean
): Promise<void> => {
  try {
    const response = await fetch(`${TODO_BASE_URL}/${todoId}`, {
      method: 'put',
      headers: {
        authorization: `Bearer ${getToken()}`,
        'Content-type': 'application/json',
      },
      body: JSON.stringify({
        todo: todoText,
        isCompleted,
      }),
    });
        ...
  } catch (error: any) { ... }
};
```

<br />

- 개선 방향
  - 개발 피로를 줄이고 효율적으로 유지보수를 할 수 있도록 fetchClient 함수를 만들었습니다.
  - 해당 함수에서 기존 fetch api로 구현된 함수에서 중복되는 header 옵션을 토큰의 유무에 따라 분기처리하는 로직을 구현했습니다.

```tsx
import { getToken } from '../utils/token';

export const fetchClient = (url: string, options: RequestInit): Promise<Response> => {
  const accessToken = getToken();
  if (accessToken) {
    const newOptions = {
      ...options,
      headers: {
        'Content-Type': 'application/json',
        Authorization: `Bearer ${accessToken}`,
      },
    };
    return fetch(url, newOptions);
  }
  const newOptions = {
    ...options,
    headers: {
      'Content-Type': 'application/json',
    },
  };
  return fetch(url, newOptions);
};
```

<br />

- 적용 방법
  - 아래 코드와 같이 header를 제외한 나머지 api 옵션을 넣어주면 됩니다.

```tsx
export const getTodos = async (): Promise<TodoItemState[]> => {
  try {
    const response = await fetchClient(TODO_BASE_URL, { method: 'get' });
    ...
  } catch (error: any) { ... }
};

export const createTodo = async (todo: string): Promise<void> => {
  try {
    const response = await fetch(TODO_BASE_URL, {
      method: 'post',
      body: JSON.stringify({ todo }),
    });
    ...
  } catch (error: any) { ... }
};

export const updateTodo = async (
  todoId: number,
  todoText: string,
  isCompleted: boolean
): Promise<void> => {
  try {
    const response = await fetchClient(`${TODO_BASE_URL}/${todoId}`, {
      method: 'put',
      body: JSON.stringify({
        todo: todoText,
        isCompleted,
      }),
    });
    ...
  } catch (error: any) { ... }
};
```