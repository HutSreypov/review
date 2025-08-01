# ALGORITHM
```python
1.Simple Reverse string specify on python have negative index of text:
text = "Hello Baby"

Expect result is: ybaB plleH

text = "Hello Baby"
reverseText = ""
for index in range(1,len(text)+1):
    reverseText += text[-index]
print(reverseText)

#Output:ybaB plleH

```
```python
2.Reverse this string of text:
text = "Hello Baby"

Expect result is:ybaB plleH

text = "Hello Baby"
lastIndex = len(text) - 1
reverseText = ""
for index in range(len(text)):
    reverseText += text[lastIndex - index]
print(reverseText)

#Output:ybaB plleH

```

```python
3. Find index of odd number of array:
arr = [5,7,8,4,3]

Expect result is:[ 0 , 1 , 4]

arr = [5,7,8,4,3]
indexOfOdd = []
for i in range(len(arr)):
    if arr[i] % 2 == 1:
        indexOfOdd.append(i)
print(indexOfOdd)

#Output:[ 0 , 1 , 4]
```


```python
4. find average of array by using function.array=[5,7,8,4,3]

Expect result is: 5.4

arr = [5,7,8,4,3]
average = 0
sum = 0
for value in arr:
    sum += value
average = sum / len(arr)
print(average)

#Output:5.4
```
```python
5. print name of array dictionary
Expect result is: bopha ,thida,kanha
   
arr = [
    {'name': 'bopha', 'age':18},
    {'name': 'thida', 'age':12},
    {'name': 'kanha', 'age':16},
] 
for dics in arr:
    print(dics['name'])

#Output: 
    bopha
    thida
    kanha

```

```python
6. find sum value of array
Expect result is:27
arr = [5,7,8,4,3]
sum = 0
for value in arr:
    sum  += value
print(sum)

#Output: 27

```

```python
7. Find Even number this Array:
arr=[5,7,8,4,3]

Expect result is: 8, 4

arr=[5,7,8,4,3]
for num in arr:
    if num% 2==0:
        print(num)

#Output: 8 ,4

```

```python
8.Find minimun number this Array:
arr=[10,40,20,4,3]

Expect result is: 3

arr=[10,40,20,4,3]
min = arr[0]
for num in arr:
    if num < min:
        min = num
print(min)

#Output: 3
```

```Python
9. Move one step to right of array:
arr = [0,0,1,0,0]

Expect result is: [0,0,0,1,0]

arr = [0,0,1,0,0]
isFound = Flase
for i in range(len(arr)-1):
    if arr[i] == 1 and not isFound:
        arr[i] = 0
        arr[i+1]=1
        isFound = True
print(arr)

#Output: [0,0,0,1,0]
```

```Python
10. Move one step to left of array
arr = [0,0,1,0,0]

Expect result is: [0,1,0,0,0]

arr = [0,0,1,0,0]
isFound = Flase
for i in range(len(arr)-1):
    if arr[i] == 1 and not isFound:
        arr[i] = 0
        arr[i-1]=1
        isFound = True
print(arr)

#Output: [0,1,0,0,0]
```

```Python
11. Find Maximam number of array:
arr = [10,40,20,4,3]

Expect result is:40

arr = [10,40,20,4,3]
max = arr[0]
for value in arr:
    if value > max:
        max = value
print(max)

#Output: 40
```

```python
12. Sum value row in Array 2D:
arr2D = [
    [1,2,3],
    [4,5,6],
    [7,8,9],
]

Expect result is:[6,15,24]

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

#Output: [6,15,24]
```
