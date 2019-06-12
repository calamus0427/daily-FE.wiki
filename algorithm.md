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

# 背包问题
从给定的无序、不重复的数组 A 中，取出 N 个数，使其相加和 为 M
```javascript
// 我的一个解法
var getCombinationBySum = function (arr,num,target){
    var sum = function(arr){
        let result = arr.reduce(function(num,item,index){     
            return num+item;
        });
        return result
    };
    var getCombination = function(arr, num) {  //  索引数组 操作数数量
        var r=[];
        (function f(t,a,n){
            if (n == 0) return r.push(t);
            for (var i=0,l=a.length; i<=l-n; i++) {
                f(t.concat(a[i]), a.slice(i+1), n-1);
            }
        })([],arr,num);
        return r.map(item =>{
            return {
                sum:sum(item),
                list:item
            }
        });
    };
    var  getCombBySum = function(arr,target){
        let result  = arr.filter( item =>{
            return item.sum === target
        }).map(item =>{
            return item.list
        })
        return result
    }
    return getCombBySum(getCombination(arr,num),target)
}
console.log('getCombination返回的值：', getCombinationBySum([1, 2, 3, 4, 4,1],3,6))
```

```javascript
// 网上的答案
function getCombBySum(array,sum,tolerance,targetCount){
    /*
    array： 数据源数组，必选；
    sum： 相加的和，必选；
    tolerance： 容差，如果不指定此参数，则相加的和必须等于sum参数，指定此参数可以使结果在容差范围内浮动，可选；
    targetCount： 操作数数量，如果不指定此参数，则结果包含所有可能的情况，指定此参数可以筛选出固定数量的数相加，假如指定为3，那么结果只包含三个数相加的情况，可选；
    返回值： 返回的是数组套数组结构，内层数组中的元素是操作数，外层数组中的元素是所有可能的结果；
    */
    var util = {
      /*
        get combination from array
        arr: target array
        num: combination item length
        return: one array that contain combination arrays
      */
      /*获取所有的可能组合
      如果是[1,2,3,4,5]取出3个，那么可能性就有10种 C(5,3)= C(5,2)
      公式： 
      全排列  P(n,m)=n!/(n-m)!
      组合排列 P(n,m)=n!/m!/(n-m)!
      C(5,2)=5!/2!*3!=5*4*3*2*1/[(2*1)*(3*2*1)]=10
      这是使用了循环加递归做出了组合排序
      */
        getCombination: function(arr, num) {  //  索引数组 操作数数量
        var r=[];
        (function f(t,a,n){
            if (n == 0) return r.push(t);
            for (var i=0,l=a.length; i<=l-n; i++) {
                f(t.concat(a[i]), a.slice(i+1), n-1);
            }
        })([],arr,num);
        return r;
        },
        // 获取数组的索引
        getArrayIndex: function(array) {
        var i = 0,
            r = [];
        for(i = 0;i<array.length;i++){
            r.push(i);
        }
        
        return r;
        }
    },
        
    logic = {
      //  对数组进行排序
      //  获取数组中比sum小的数
      init: function(array,sum) {  //初始化去除不可能的元素
        // clone array
        var _array = array.concat(),
        r = [],
        i = 0;
        // sort by asc
        _array.sort(function(a,b){
          return a - b;
        });
        // 当它小于或等于总和时获得所有数字
        for(i = 0;i<_array.length;i++){
          if(_array[i]<=sum){
            r.push(_array[i]);
          }else{
            break;
          }
        }
        console.log('初始化后的数据源:', r);
        return r;
      },
      // important function
      core: function(array,sum,arrayIndex,count,r){
        var i = 0,
          k = 0,
          combArray = [],
          _sum = 0,
          _cca = [],
          _cache = [];
        
        if(count == _returnMark){
          return;
        }
        // 获取当前的计数总和
        // 这里排序的不是原来的数组,而是求的索引后的数组
        combArray = util.getCombination(arrayIndex,count);
        console.log('getCombination返回的值：', combArray);
        for(i = 0;i<combArray.length;i++){
          _cca = combArray[i];
          _sum = 0;
          _cache = [];
          // calculate the sum from combination
          for(k = 0;k<_cca.length;k++){
            _sum += array[_cca[k]];
            _cache.push(array[_cca[k]]);
          }
          if(Math.abs(_sum-sum) <= _tolerance){
            r.push(_cache);
          }      
        }
  
        logic.core(array,sum,arrayIndex,count-1,r);
      }
    },

    r = [],
    _array = [],
    _targetCount = targetCount || 0,
    _tolerance = tolerance || 0,
    _returnMark = 0;

    
    _array = logic.init(array,sum);
    if(_targetCount){
        _returnMark = _targetCount-1;
    }
    console.log('_targetCount的值:', _targetCount);
    console.log('sum:',sum );
    console.log('_returnMark的值:', _returnMark);
  
    logic.core(_array,sum,util.getArrayIndex(_array),(_targetCount || _array.length),r);
  
    return r;
  }
  var res1 = getCombBySum([1, 2, 3, 4, 4,1], 6, null, 3);
  // var res2 = getCombBySum([1, 2, 3, 4, 5, 9, 7, 10, 8], 9, null, null);
  console.log(res1);
  // console.log(res2);
```

# 找出字符串中出现最多次的字母
### 正则匹配法
```javascript
var theMost = function (str){
    var strArr = str.split('').sort()
    .join('').match(/([\A-Za-z])\1*/g)
    .sort((a,b)=>b.length-a.length)
    .filter((item,index,arr)=>{
        return item.length === arr[0].length
    })
    .map((item) =>{
        return item[0]
    })
    .join(',')
    return strArr
}
console.log(theMost('abbbbcdaaafgrdef'))
```

### es6方法
```javascript
//1
var getSum = function(s){
    let newSum = [...s].reduce((res, c) => {
        res[c]?res[c]++:res[c]=1;
        return res},{})
    let arr = Object.entries(newSum).filter((item)=>{
        return item[1] === Object.values(newSum)[0]
    }).map(item =>{
        return item[0]
    }).join(',')

    return arr
         
}

console.log(getSum("abbbcsssssssafafff"))
//2
var getFre = function(str){
    var arr = str.split('').reduce(function(acc, elem){ acc[elem] = (acc[elem]||0)+1  ; return acc;}, {});
    var result = Object.keys(arr).sort(function(a,b){ return arr[a] - arr[b]}).pop();
    return result
}

console.log(getFre("adsafdsfdf"))

```


# 排序
## 快排
```js
function quickSort(arr) {
  if(arr.length<=1) {
  	return arr;
  }
  var s = Math.floor(arr.length/2);
 
  var temp = arr.splice(s,1);
  
  var left=[];
  var right=[];
  for(var i=0;i<arr.length;i++) {
    if(arr[i]<temp) {
      left.push(arr[i]);
    }
    if(arr[i]>=temp) {
      right.push(arr[i]);
    }
  }
  
  return quickSort(left).concat(temp,quickSort(right));  
  
}

```