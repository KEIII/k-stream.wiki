# React 18+

React 18 introduced new hook [useSyncExternalStore](https://react.dev/reference/react/useSyncExternalStore) for external stores:

```typescript
export function useStream<T>(stream: BehaviourSubject<T>): T;
export function useStream<T>(stream: Stream<T>): T | null;
export function useStream<T>(stream: Stream<T>): T | null {
  const valueRef = useRef<T>(stream.snapshot());
  const streamRef = useRef(stream);

  // Handle dynamic stream replacement: sync refs during render (avoids tearing in Concurrent Mode)
  if (streamRef.current !== stream) {
    streamRef.current = stream;
    valueRef.current = stream.snapshot();
  }

  return useSyncExternalStore(
    useCallback(
      (onStoreChange: () => void) =>
        stream.subscribe({
          next: (value) => {
            valueRef.current = value;
            onStoreChange();
          },
        }).unsubscribe,
      [stream]
    ),
    () => valueRef.current,
    stream.snapshot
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
    stream.snapshot()
  );

  useLayoutEffect(() => {
    next(stream.snapshot()); // observable value may change between render and value commit
    return stream.subscribe({ next }).unsubscribe;
  }, [stream, next]);

  return value;
}
```