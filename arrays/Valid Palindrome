# 125. Valid Palindrome
- **Pattern:** Two pointers (opposite ends + skip invalid) | **Difficulty:** Easy
- **Constraint:** Ignore non-alphanumeric characters and case; digits (`0-9`) count
- **Invariant:** All valid characters outside `[left, right]` match symmetrically; `left` and `right` skip non-alphanumeric chars before comparing
- **Complexity:** Time `O(n)` | Space `O(1)`

## Approaches (Brief)
- **Filter + Reverse:** Build cleaned lowercase string and compare with reverse (`O(n)` time, `O(n)` space).
- **Optimal (In-Place Two Pointers):** Skip non-alphanumeric characters via ASCII codes (`48-57`, `65-90`, `97-122`), normalize uppercase (`+32`), compare, and move inward.

```js
/**
 * @param {string} s
 * @return {boolean}
 */
var isPalindrome = function (s) {
  let left = 0;
  let right = s.length - 1;

  const isAlphaNum = (code) =>
    (code >= 48 && code <= 57) ||
    (code >= 65 && code <= 90) ||
    (code >= 97 && code <= 122);

  while (left < right) {
    while (left < right && !isAlphaNum(s.charCodeAt(left))) left++;
    while (left < right && !isAlphaNum(s.charCodeAt(right))) right--;

    let lCode = s.charCodeAt(left);
    let rCode = s.charCodeAt(right);
    if (lCode >= 65 && lCode <= 90) lCode += 32;
    if (rCode >= 65 && rCode <= 90) rCode += 32;

    if (lCode !== rCode) return false;
    left++;
    right--;
  }

  return true;
};
