ksRepeatWithDelay.ts

```typescript
import { ksDelay, ksRepeatWhen, Transformer } from '@keiii/k-stream';

export const ksRepeatWithDelay = <A>(ms: number): Transformer<A, A> => {
  return stream => stream.pipe(ksRepeatWhen(x => x.pipe(ksDelay(ms))));
};
```