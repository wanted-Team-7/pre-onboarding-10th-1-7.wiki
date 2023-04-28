create, update, delete todo 시에 동일하게 작성되었던 코드를 onReadTodo 함수로 분리하여 관리했습니다.
- 변경 전

```tsx
useEffect(() => {
  // 아래 onCreateTodo onUpdateTodo onDeleteTodo 에서도 
  // 여러번 중복되는 fetchTodos 함수
    const fetchTodos = async () => {
      const fetchedTodos = await getTodos();
      setTodoItems(() => fetchedTodos);
    };

    fetchTodos();
  }, []);

  const onCreateTodo = async (todo: string) => {
    await createTodo(todo);
    // 중복
    const updatedTodos = await getTodos();
    setTodoItems(() => updatedTodos);
  };

  const onUpdateTodo = async (todoId: number, todoText: string, isCompleted: boolean) => {
    await updateTodo(todoId, todoText, isCompleted);
    // 중복
    const updatedTodos = await getTodos();
    setTodoItems(() => updatedTodos);
  };

  const onDeleteTodo = async (todoId: number) => {
    await deleteTodo(todoId);
    // 중복
    const updatedTodos = await getTodos();
    setTodoItems(updatedTodos);
  };
```

- 변경 후

```tsx
useEffect(() => {
    onReadTodo();
  }, []);

// useEffect 밖으로 함수를 분리하고,
// 기능을 명확하게 하기 위해 fetchTodos -> onReadTodo 로 함수 이름을 변경했습니다. 
  const onReadTodo = async () => {
    const fetchedTodos = await getTodos();
    setTodoItems(fetchedTodos);
  };

  const onCreateTodo = async (todo: string) => {
    await createTodo(todo);
    onReadTodo();
  };

  const onUpdateTodo = async (todoId: number, todoText: string, isCompleted: boolean) => {
    await updateTodo(todoId, todoText, isCompleted);
    onReadTodo();
  };

  const onDeleteTodo = async (todoId: number) => {
    await deleteTodo(todoId);
    onReadTodo();
  };
```