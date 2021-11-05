# 1.Two Sum  
## 問題  
  > Given an array of integers `nums` and an integer `target`, return indices of the two numbers such that they add up to `target`.  
  > You may assume that each input would have **exactly one solution**, and you may not use the same element twice.  
  > You can return the answer in any order.  

  **Example 1**  
  ```
  Input: nums = [2,7,11,15], target = 9
  Output: [0,1]
  Output: Because nums[0] + nums[1] == 9, we return [0, 1].
  ```
  **Example 2**  
  ```
  Input: nums = [3,2,4], target = 6
  Output: [1,2]
  ```
  **Example 3**  
  ```
  Input: nums = [3,3], target = 6
  Output: [0,1]
  ```  

## 回答
  ```python
  def twoSum(self, nums: List[int], target: int) -> List[int]:
        search_key = {}
        for i in range(len(nums)):
            if (target - nums[i]) in search_key:
                return [search_key[target - nums[i]],i]
            else :
                search_key[nums[i]] = i 
  ```
ヒント：HashMap

# メモ（手こずった問題）
* 1603 Design Parking System  
* 938. Range Sum of BST