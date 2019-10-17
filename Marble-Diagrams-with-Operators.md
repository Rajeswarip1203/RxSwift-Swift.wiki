A Marble Diagram visualizes the transformation of an observable sequence. It consists of the input stream on top, the output stream at the bottom and the actual transformation function in the middle.
### 1. Filter() :
Emits only those items from an Observable that pass a predicate test (certain condition is met). This is one of the most commonly used operators.
![](https://miro.medium.com/max/1486/1*t7F6N5eo7IQiq44VkjQMQQ.png)

### 2. map():
Transforms the items emitted by an Observable by applying a function to each item (or converting from one item type into another). This is one of the most commonly used operators.

![](https://miro.medium.com/max/700/1*LNmVKOum63rRnln1fGM7dA.png)

### 3. flatMap():
Transforms the items in Observable stream into separate Observables, then flattens them into a single Observable stream.

![](https://miro.medium.com/max/1280/1*HnjrvlaOGvVRmSs1uSUiqA.png)

### 4. Map():
To transform Elements emitted from an observable Sequence, before they reach their subscribers, you use the map operator. Imagine a transformation that multiplies each value of a sequence with 10 before emitting.

![](https://miro.medium.com/max/750/1*2h-T4aCgN8eK_86_YbdoRQ.png)

### 5. FlatMap():
Imagine an Observable Sequence that consists of objects that are themselves Observables and you want to create a new Sequence from those. This is where FlatMap comes into play. FlatMap merges the emission of these resulting Observables and emitting these merged results as its own sequence.

![](https://miro.medium.com/max/750/1*pn9jILzX6bjYB562L3qR-g.png)

### 6. Scan(): 
Scan starts with an initial seed value and is used to aggregate values just like reduce in Swift.

![](https://miro.medium.com/max/750/1*EM6Goaram46b3JzvptJhhw.png)

### 7. DistinctUntilChanged() :
If you just want to emit next Events if the value changed from previous ones you need to use distinctUntilChanged.

![](https://miro.medium.com/max/1500/1*jZI0i4_XbT_YVnR-mz-Aaw.png)

### 8. StartWith(): 
If you want an Observable to emit a specific sequence of items before it begins emitting the items normally expected from it, use the startWith operator.

![] (https://miro.medium.com/max/1500/1*r8JwfAjyrvJKM0PqchNiXg.png)

### 9. Merge() :
You can combine the output of multiple Observables so that they act like a single Observable, by using the Merge operator.

![](https://miro.medium.com/max/1500/1*ARwzMPTFUptBXSyuv1THTA.png)

### 10. Zip() :
You use the Zip method if you want to merge items emitted by different observable sequences to one observable sequence.

![](https://miro.medium.com/max/1500/1*ddPtQlF3uI6PwBbCG-rhcw.png)

