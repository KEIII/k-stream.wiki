# React 18+

React 18 introduced new hook [useSyncExternalStore](https://react.dev/reference/react/useSyncExternalStore) for external stores:

```typescript
export function useStream<T>(stream: BehaviourSubject<T>): T;
export function useStream<T>(stream: Stream<T>): T | null;
export function useStream<T>(stream: Stream<T>): T | null {
  const getSnapshot = useCallback(() => stream.snapshot() ?? null, [stream]);
  return useSyncExternalStore(
    useCallback((next) => stream.subscribe({ next }).unsubscribe, [stream]),
    getSnapshot,
    getSnapshot
  );
}
```

# React 17

```typescript
export function useStream<T>(stream: BehaviourSubject<T>): T;
export function useStream<T>(stream: Stream<T>): T | null;
export function useStream<T>(stream: Stream<T>): T | null {
  const [value, next] = useReducer(
    (_, action) => action,
    stream.snapshot() ?? null
  );

  useLayoutEffect(() => {
    next(stream.snapshot() ?? null); // observable value may change between render and value commit
    return stream.subscribe({ next }).unsubscribe;
  }, [stream, next]);

  return value;
}
```