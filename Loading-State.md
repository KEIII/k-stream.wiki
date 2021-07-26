ksLoading.ts

```typescript
import {
  ksConcat,
  ksMap,
  ksOf,
  ksScan,
  ksSwitch,
  Stream,
  Transformer,
  Option,
  none,
  some,
} from '@keiii/k-stream';

export type LoadingState<T> = {
  loading: boolean;
  response: Option<T>;
};

const initialState = {
  loading: false,
  response: none,
};

const reduceState = <A>(
  currentState: LoadingState<A>,
  patchState: Partial<LoadingState<A>>,
) => {
  return {
    ...currentState,
    ...patchState,
  };
};

const loadingTrue = ksOf({ loading: true });

const loadedResponse = <A>(b: A): LoadingState<A> => {
  return {
    loading: false,
    response: some(b),
  };
};

/**
 * Transform a stream of requests into a stream of a state with loading indicator.
 */
export const ksLoading = <A, B>(
  project: (a: A) => Stream<B>,
): Transformer<A, LoadingState<B>> => {
  return stream => {
    return stream
      .pipe(
        ksSwitch(a => {
          return ksConcat(
            loadingTrue,
            project(a).pipe(ksMap(loadedResponse)),
          );
        }),
      )
      .pipe(
        ksScan<Partial<LoadingState<B>>, LoadingState<B>>(
          reduceState,
          initialState,
        ),
      );
  };
};
```