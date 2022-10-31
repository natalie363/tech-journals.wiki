## Lists
Lists are a mutable Python data type. This means that they can be modified and changed. Lists are contain within square brackets and objects within the list are separated by commas.

Ex: myList = ["This", "is", "a", "list"]
### Useful Commands for Lists
* Append - This adds a value to the end of a list - `list.append(value)`
* Insert - This adds a value to a particular index position - `list.insert(index, value)`
* Remove - removes first occurrence of item from list - `list.remove(value)`
* Pop - removes item from list via index value - `list.pop(index)`
### Nested Lists
* Lists can be created inside of lists

Using functions within nested lists:
> * Call Value - `list[listIndex][itemIndex]`
> * Append - `list[listIndex].append[itemIndex]`
> * Insert - `list[listIndex].insert[itemIndex]`
> * Pop - `list[listIndex].pop[itemIndex]`
> * Remove - `list[listIndex].remove(value)`

### Example code to check each value of a nested list:

![image](https://user-images.githubusercontent.com/112715413/199045410-d45f5560-0aa1-44ae-a890-2f91f6d76166.png)

## Tuples
Tuples are very similar to lists. However, they are an immutable data type. This means that they cannot be modified or changed, although they can be completely overwritten. Tuples are contained within parentheses and objects in the list are separated by commas. 

Ex: myTuple = ("This", "is", "a", "tuple") 

### Useful Commands for Both
* Length - counts number of items - `len(list)`
* Max - gets the max value or longest string - `max(list)`
* Min - gets the minimum value or shortest string - `min(list)`
* Sum - gets the sum of all items in list or tuple - `sum(list)`
* List - converts to a list - `list(tuple)`
* Tuple - converts to a tuple - `tuple(string)`