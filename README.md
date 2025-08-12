# data-structures
✅ Problem 1: Sum of all distinct elements
pseudo
ALGORITHM distinct_sum
VAR
  set1[4] ← [3, 1, 7, 9]
  set2[5] ← [2, 4, 1, 9, 3]
  sum ← 0
  i, j ← INTEGER
  isCommon ← BOOLEAN
BEGIN
  // Loop for set1
  FOR i FROM 0 TO 3 DO
    isCommon ← FALSE
    FOR j FROM 0 TO 4 DO
      IF set1[i] = set2[j] THEN
        isCommon ← TRUE
    END FOR
    IF NOT isCommon THEN
      sum ← sum + set1[i]
  END FOR

  // Loop for set2
  FOR i FROM 0 TO 4 DO
    isCommon ← FALSE
    FOR j FROM 0 TO 3 DO
      IF set2[i] = set1[j] THEN
        isCommon ← TRUE
    END FOR
    IF NOT isCommon THEN
      sum ← sum + set2[i]
  END FOR
