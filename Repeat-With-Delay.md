https://codesandbox.io/s/ksrepeatwithdelay-7khd5

ksRepeatWithDelay.ts

```typescript
import { ksDelay, ksRepeatWhen, Transformer } from '@keiii/k-stream';

/**
 * Perform some action regularly with specific delay between.
 */
export const ksRepeatWithDelay = <A>(ms: number): Transformer<A, A> => {
  return stream => stream.pipe(ksRepeatWhen(x => x.pipe(ksDelay(ms))));
};
```