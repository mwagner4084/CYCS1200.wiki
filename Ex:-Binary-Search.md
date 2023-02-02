Input parameters:
integer array (sorted)
target value (integer)

Return: Array index of value or "not found" message

Ex: integer numbers[10] = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10}

Algorithm: 

Find length of array. 
int low = 0
int high = highest index

until low = high
if x = arr[mid]
print mid
return success

else (x greater than mid)
low = mid + 1

else 
high = mid - 1