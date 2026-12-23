# 344. Reverse String
- **Pattern:** Two pointers (opposite ends / inward swap) | **Difficulty:** Easy
- **Constraint:** In-place modification (`O(1)` auxiliary space)
- **Invariant:** Elements outside `[left, right]` are already reversed and fixed; `left < right` until pointers meet/cross
- **Complexity:** Time `O(n)` | Space `O(1)`

## Approaches (Brief)
- **Extra Array / Built-in Copy:** Build a reversed copy (`O(n)` space) — violates in-place constraint.
- **Optimal (Opposite Two Pointers):** Swap `s[left]` and `s[right]`, then move both pointers inward.

```js
/**
 * @param {character[]} s
 * @return {void}
 */
var reverseString = function (s) {
  let left = 0;
  let right = s.length - 1;

  while (left < right) {
    [s[left], s[right]] = [s[right], s[left]];
    left++;
    right--;
  }
};
