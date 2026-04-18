# React 18 

[Codesandbox Demo](https://codesandbox.io/s/k-stream-usesyncexternalstore-7rplzl?file=/src/App.tsx)

React 18 introduced new hook [useSyncExternalStore](https://react.dev/reference/react/useSyncExternalStore) for external stores:

```typescript
function useStream<T>(stream: Stream<T>): T | null {
  const getSnapshot = useCallback(() => stream.snapshot() ?? null, [stream]);
  return useSyncExternalStore(
    useCallback((next) => stream.subscribe({ next }).unsubscribe, [stream]),
    getSnapshot,
    getSnapshot
  );
}
```

# React 17

[Codesandbox Demo](https://codesandbox.io/s/elastic-lederberg-wwymc)

useStream.ts
```typescript
import { Stream } from '@keiii/k-stream';
import { Reducer, useLayoutEffect, useReducer } from 'react';

export const useStream = <T>(stream: Stream<T>): T | null => {
  const [value, next] = useReducer<Reducer<T | null, T | null>>(
    (_, action) => action,
    stream._unsafeLastValue() ?? null,
  );

  useLayoutEffect(() => {
    next(stream._unsafeLastValue() ?? null); // observable value may change between render and value commit
    return stream.subscribe({ next }).unsubscribe;
  }, [stream]);

  return value;
};
```

useBehaviourSubject.ts
```typescript
import { BehaviourSubject } from '@keiii/k-stream';
import { Reducer, useLayoutEffect, useReducer } from 'react';

export const useBehaviourSubject = <T>(s: BehaviourSubject<T>): T => {
  const [value, next] = useReducer<Reducer<T, T>>(
    (_, action) => action,
    s.getValue(),
  );

  useLayoutEffect(() => s.subscribe({ next }).unsubscribe, [s]);

  return value;
};
```