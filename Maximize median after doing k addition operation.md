Given an array arr[] consisting of positive integers and an integer k. You are allowed to perform at most k operations, where in each operation, you can increment any one element of the array by 1. Determine the maximum possible median of the array that can be achieved after performing at most k such operations.

Note: The median of an array is defined as the middle element when the array (after sorting) has an odd size, or the average of the two middle elements when the array (after sorting) has an even size.

Examples:
```
Input: arr[] = [1, 3, 4, 5], k = 3
Output: 5
Explanation: We can add +2 to the second element and +1 to the third element to get the array [1, 5, 5, 5]. After sorting, the array remains [1, 5, 5, 5]. Since the length is even, the median is (5 + 5) / 2 = 5.
```
```
Input: arr[] = [1, 3, 6, 4, 2], k = 10
Output: 7
Explanation: After applying operations optimally, we can transform the array to [1, 3, 7, 7, 7] (one possible way). Sorted array becomes [1, 3, 7, 7, 7]. Since the length is odd, the median is the middle element 7.
```
Constraints:
1 ≤ arr.size() ≤ 105
0 ≤ arr[i], k ≤ 109

```cpp
class Solution {
  public:
    int maximizeMedian(vector<int>& arr, int k) {
      sort(arr.begin(), arr.end());
      int n = arr.size();
     int index = (n % 2 == 0) ? (n-1)/ 2 : n/ 2;
      long long kk = k;
        int i;
      for ( i = index; i < n - 1; i++) {
          long long need = 1LL * (i + 1 - index) * (arr[i + 1] - arr[index]);
          if (need <= kk) {
              kk -= need;
              arr[index] = arr[i + 1]; 
          } else {
              arr[index] += kk / (i + 1 - index);  
              kk=0;break;
          }
      }
      if (kk > 0) {
          arr[index] += kk / (n - index);
      }
      if(i==index && n%2==0) return (arr[index]+arr[index+1])/2;
      else return arr[index];
    }
};
```
