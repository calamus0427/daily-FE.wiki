# 两数之和
### 法1
执行用时: 84 ms	 内存消耗:35.6 MB
```javascript
/**
 * @param {number[]} nums
 * @param {number} target
 * @return {number[]}
 */
var twoSum = function(nums, target) {
    let map = new Map()
    for (let i = 0; i < nums.length; i++) {   
        if(map.has(target - nums[i])){
                return [map.get(target - nums[i]), i]
           }
       map.set(nums[i], i)
    }
};
```

### 法2
冒泡排序
```javascript
var twoSum = function(arr, sum) {
    if (!Array.isArray(arr)) return [0,0];

    for (var i = 0; i < arr.length - 1; i++) {
        if (arr[i] > sum) continue;

        for (var j = 0; j < arr.length; j++) {
            if (arr[j] > sum) continue;

            if (arr[i] + arr[j] == sum) return [i, j];
        }
    }

    return [0,0];
}
```

### 法3
执行用时: 332 ms	 内存消耗:33.4 MB（我的解法
查找，时间复杂度为O(nlogn)，二分查找的时间复杂度为O(log2n)，最坏的情况是遍历了整个数组，即时间复杂度为O(n)，那么整体的时间复杂度为O(nlog2n)，效果上要优于冒泡排序的方式。

```javascript
/**
 * @param {number[]} nums
 * @param {number} target
 * @return {number[]}
 */
var twoSum = function(nums, target) {
    for(let i = 0 ; i < nums.length ; i++){
        let endN = target - nums[i] ;
        let endNIndex = nums.indexOf(endN) ;
        if(endNIndex !==i && endNIndex > -1){
            return [i,endNIndex] ;
        }
    }
    
};
```

### 法5
快排
```javascript
var twoSum = function(arr, sum) {
    if (!Array.isArray(arr)) return null;

    arr.sort();

    for (var i = 0, j = arr.length - 1; i < j;) {
        if (arr[i] + arr[j] < sum) i++;

        else if (arr[i] + arr[j] > sum) j--;

        else return [i, j];
    }

    return null;
}
```
