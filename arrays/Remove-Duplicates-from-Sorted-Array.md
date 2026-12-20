# 26. Remove Duplicates from Sorted Array
- **Pattern:** Two pointers (same-direction read/write) | **Difficulty:** Easy
- **Constraint:** In-place deduplication; return `k` (count of unique elements)
- **Invariant:** `[0..write]` holds unique sorted values; `read` scans ahead for new values
- **Complexity:** Time `O(n)` | Space `O(1)`

## Approaches (Brief)
- **Extra Array:** Copy unique values into `arrNew`, copy back to `nums` (`O(n)` space).
- **Optimal (In-Place):** Overwrite `nums[++write]` whenever `nums[read] !== nums[write]`; optionally set `nums.length = write + 1`.

```js
/**
 * @param {number[]} nums
 * @return {number}
 */
var removeDuplicates = function (nums) {
  if (nums.length === 0) return 0;

  let write = 0;
  for (let read = 1; read < nums.length; read++) {
    if (nums[read] !== nums[write]) {
      write++;
      nums[write] = nums[read];
    }
  }

  nums.length = write + 1;
  return write + 1;
};
