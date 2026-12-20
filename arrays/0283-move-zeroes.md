# 283. Move Zeroes
- **Pattern:** Two pointers (swap) | **Difficulty:** Easy
- **Constraint:** In-place, no extra copy (`O(1)` auxiliary space)
- **Invariant:** `[0..write)` = non-zeros in order; `[write..read)` = zeros
- **Complexity:** Time `O(n)` | Space `O(1)`

## Approaches (Brief)
- **Brute:** Temp array + zero count (`O(n)` space) — violates constraint.
- **Better:** Overwrite non-zeros, then zero-fill tail (2 passes, `O(1)` space).
- **Optimal:** Single-pass swap when `nums[read] !== 0` (`read !== write` guard).
```js

var moveZeroes = function (nums) {
  let write = 0;
  for (let read = 0; read < nums.length; read++) {
    if (nums[read] !== 0) {
      if (read !== write) {
        [nums[write], nums[read]] = [nums[read], nums[write]];
      }
      write++;
    }
  }
};
