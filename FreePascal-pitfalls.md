# FreePascal pitfalls

Rules learned while writing PJA, all measured and none obvious. The first two are in `pas/pja.inc`.

- **`{$R+}` does not check pointer accesses.** `p[10]` with `p: PByte` reads
  out of range without any error. Validation works only on arrays.
- **With `{$Q+}`, `for i := 0 to n - 1` with unsigned `n` and `n = 0` raises
  `EIntOverflow`.** Lengths and indices are signed, and loops use `High()`.
- **On i386, `Int64` is not ordinal**: it cannot be a `for` variable, and the
  error only shows up when compiling for 32 bits. Counters in `SizeInt`, and
  byte positions in `Int64`.
- **`for s in ['short', 'much_longer']` truncates the literals** to the length
  of the first one, and with numbers it builds a **set** of bytes. Iterate over
  a declared constant array instead.
- **On Unix, `TFileStream.Create(f, fmOpenRead)` takes an exclusive `flock`.**
  A second open of the same file, even in the same process, fails with
  `EAGAIN`. For reading: `fmOpenRead or fmShareDenyNone`.
- **FPC does not warn about an unset `Result` if some path does `Exit(value)`.**
  `pjafs.Parent` returned whatever was left in the register, and it showed up
  as an **intermittent** failure (1 run in ~10). `pas/results.py` stops the build.
- **Pascal is case-insensitive.** A variable `version` shadowed the constant
  `VERSION` and no future version was rejected; a variable `plain` shadowed the
  function `Plain`. The compiler does not warn in either case (the second was
  caught only because the types did not match).
  `pas/collisions.py` stops the build.
- **On 64 bits, FPC multiplies two `Cardinal`s in 64 bits.** A hash meant to
  wrap at 32 bits kept its high bits until the product was wrapped in
  `Cardinal()`.
- **A global written from several threads costs more than it seems.** The
  cost accounting wrote one per coefficient from every band thread; the cache
  line bouncing between cores made each band three times slower.
- **In a DLL, FPC 3.2.2's heap can delete its own lock.** It counts the
  threads using it, the one that loaded the DLL first, and deletes `heap_lock`
  when the count comes back to zero. 7-Zip's file manager loads codecs from a
  short-lived thread: once it ended, the next block freed by a thread other than
  its owner (every new thread frees one) entered a deleted critical section, and
  7zFM crashed testing a PJA archive (up to 0.6.1). Since 0.6.2 the Windows
  libraries use the process heap (`pas/pjaheap.pas`, first in their uses).
