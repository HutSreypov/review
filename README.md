# ALGORITHM

## Exercise 2
- Simple Reverse string specify on python have negative index of text:
text = "Hello Baby"
- Expect result is: ybaB plleH

```python
text = "Hello Baby"

reverseText = ""

for index in range(1,len(text)+1):
    reverseText += text[-index]
print(reverseText)

```
*Output: ybaB plleH*


## Exercise 2
- Reverse this string of text:
text = "Hello Baby"
- Expect result is:ybaB plleH
```python
text = "Hello Baby"
lastIndex = len(text) - 1
reverseText = ""
for index in range(len(text)):
    reverseText += text[lastIndex - index]
print(reverseText)

```
*Output:ybaB plleH*

## Exercise 3

- Find index of odd number of array:
- Expect result is:[ 0 , 1 , 4]
```python
arr = [5,7,8,4,3]
indexOfOdd = []
for i in range(len(arr)):
    if arr[i] % 2 == 1:
        indexOfOdd.append(i)
print(indexOfOdd)

```
*Output:[ 0 , 1 , 4]*

## Exercise 4
-  find average of array by using function
- Expect result is: 5.4
```python
arr = [5,7,8,4,3]
average = 0
sum = 0
for value in arr:
    sum += value
average = sum / len(arr)
print(average)

```
*Output: 5.4*

## Exercise 5

- print name of array dictionary
- Expect result is: bopha ,thida,kanha
```python
arr = [
    {'name': 'bopha', 'age':18},
    {'name': 'thida', 'age':12},
    {'name': 'kanha', 'age':16},
] 
for dics in arr:
    print(dics['name'])

```
*Output: 
    bopha
    thida
    kanha*

## Exercise 6
- find sum value of array
- Expect result is:27
```python
arr = [5,7,8,4,3]
sum = 0
for value in arr:
    sum  += value
print(sum)

```
*Output: 27*

## Exercise 7
- Find Even number this Array:
- Expect result is: 8, 4

```python
arr=[5,7,8,4,3]
for num in arr:
    if num% 2==0:
        print(num)

```
*Output: 8 ,4*


## Exercise 8
- Find minimun number this Array:
- Expect result is: 3
```python
arr=[10,40,20,4,3]
min = arr[0]
for num in arr:
    if num < min:
        min = num
print(min)

```
*Output: 3*

## Exercise 9

- Move one step to right of array:
- Expect result is: [0,0,0,1,0]
```Python

arr = [0,0,1,0,0]
isFound = Flase
for i in range(len(arr)-1):
    if arr[i] == 1 and not isFound:
        arr[i] = 0
        arr[i+1]=1
        isFound = True
print(arr)

```
*Output: [0,0,0,1,0]*


## Exercise 10
- Move one step to left of array:
- Expect result is: [0,1,0,0,0]
```Python

arr = [0,0,1,0,0]
isFound = Flase
for i in range(len(arr)-1):
    if arr[i] == 1 and not isFound:
        arr[i] = 0
        arr[i-1]=1
        isFound = True
print(arr)

```
*Output: [0,1,0,0,0]*

## Exercise 11
- Find Maximam number of array:
- Expect result is:40
```Python

arr = [10,40,20,4,3]
max = arr[0]
for value in arr:
    if value > max:
        max = value
print(max)

```
*
Output: 40*

## Exercise 12
- Sum value row in Array 2D:
- Expect result is:[6,15,24]
```python
12. 
arr2D = [
    [1,2,3],
    [4,5,6],
    [7,8,9],
]
sum = 0
arr = []
for row in range(len(arr2D)):
    for col in range(len(arr2D[row])):
        sum += arr2D[row][col]
    arr.append(sum)
    sum = 0
print(arr)


```
*Output: [6,15,24]*
