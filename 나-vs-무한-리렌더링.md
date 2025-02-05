## initialValue로 객체를 넣었을 경우 발생하는 무한 리렌더링

### 문제의 원인

1. useLocalstorageQuery hook의 내부든 외부든 어디에선가 데이터를 상태를 변경하여(외부의 경우 공개된 api를 통해) hook을 리렌더링한다.
2. useLocalstorageQuery hook을 이용하여 해당 데이터를 가져다 쓰는 컴포넌트가 리렌더링된다.
3. 해당 컴포넌트에 의해 useLocalstorageQuery가 재호출된다.
4. 이때, initialValue로 새로운 참조값을 가진 객체가 들어온다.
5. 이 initialValue에 의존하는 useLocalstorageQuery hook 내부 useEffect가 트리거된다. useEffect 내부에는 데이터의 상태를 변경하는 코드가 있다.
6. 무한 리렌더링이 발생한다.


### 문제의 해결

initialValue로 들어온 값이 무엇이든 JSON.stringify를 통해 스트링화 및 직렬화시켜서 원시값으로 인식하도록 했습니다. 이를 stringifiedInitialValue라 명명했습니다. 이렇게하면 useEffect는 initialValue대신 stringifiedInitialValue에 의존하게 되는데, 원시값이므로 useEffect로 인한 무한 리렌더링이 촉발되지 않습니다.


## initialValue를 설정할 때, 매 렌더링마다 새로운 값이 설정되지 않도록 유의

사용자는 아래와 같은 상황을 주의해야합니다.

```tsx
function App(){
    
    // ...
  	const { data } = useLocalstorageQuery<TodoItem[]>('todo', [
    {
      title: '밥먹기',
      completed: false,
      id: uuidv4(), // uuidv4는 스트링 형태의 임의의 id를 리턴하는 함수
    },
  ]);
    
    // ...
  
  }
```

위 경우에도 무한 리렌더링이 발생합니다. 즉, id를 동적으로 생성해줘서 발생하는 문제인 것입니다.

### 문제의 원인

1. useLocalstorageQuery hook의 내부든 외부든 어디에선가 데이터를 상태를 변경하여(외부의 경우 공개된 api를 통해) hook을 리렌더링한다.
2. 이 데이터를 가져다 쓰는 App이 리렌더링된다.
3. useLocalstorageQuery가 재호출된다.
4. initialValue로 이전과는 다른 id를 가진 배열이 들어온다.
5. 다른 배열이므로 useEffect가 트리거된다. useEffect 내부에는 데이터의 상태를 변경하는 코드가 있다.
6. 무한 리렌더링이 발생한다.

### 문제의 해결

사용자가 이와 같은 상황을 맞이했을 경우 디버깅하기 쉽도록, 관련된 경고 메시지를 콘솔에 출력해 주는 기능을 추가했습니다.