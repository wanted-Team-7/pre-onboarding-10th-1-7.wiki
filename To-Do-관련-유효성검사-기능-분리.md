최초에 trim() === ' ' 이 부분을 읽었을 때 어떤 역할을 할지 가독성 측면에서 추론이 어렵기 때문에 isInputValid로 분리한 다음에 호출했습니다.

```tsx
  export const isInputValid = (value: string | undefined     | null) => {
  return !value || value.trim().length === 0;
  };

  const todoSubmitHandler = (e: React.FormEvent) => {
    e.preventDefault();
    const newTodo = newTodoRef.current!.value;
    if (newTodo.trim() === '') return;
    if (!isInputValid(newTodo)) return;
```
