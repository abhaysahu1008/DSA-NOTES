# 11. Container With Most Water
- **Pattern:** Two pointers (opposite ends / greedy shrink) | **Difficulty:** Medium
- **Constraint:** Find two lines that form a container holding the most water; do not slant
- **Invariant:** Width always shrinks as pointers move inward, so always move the shorter line—keeping the shorter line can never produce a larger area with a smaller width
- **Complexity:** Time `O(n)` | Space `O(1)`

## Approaches (Brief)
- **Brute Force:** Check all pairs `(i, j)` (`O(n^2)` time, `O(1)` space) — times out on large inputs.
- **Optimal (Opposite Two Pointers):** Start at `left = 0`, `right = height.length - 1`; compute area using the shorter wall, update `maxArea`, and always advance the shorter pointer inward.

```js
/**
 * @param {number[]} height
 * @return {number}
 */
var maxArea = function (height) {
  let maxArea = 0;
  let left = 0;
  let right = height.length - 1;

  while (left < right) {
    const width = right - left;
    let area;

    if (height[left] < height[right]) {
      area = height[left] * width;
      left++;
    } else {
      area = height[right] * width;
      right--;
    }

    if (area > maxArea) {
      maxArea = area;
    }
  }

  return maxArea;
};
