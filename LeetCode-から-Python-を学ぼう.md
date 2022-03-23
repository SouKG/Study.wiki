ちょっとページをリニューアルしますー
# 前言  
  Pythonを忘れないようにLeetCodeを続けようと思いつつ，問題を解く際に果たして調べた方がいいのか，それとも俺の貧弱な知識で解いた方がいいのかが分からないので，バランスを取れるように．（自主的に問題を解決するかそれとも知識を取りに行くか．．．話が深い！）  
  一応現在は自力で解いて見て，あんまり腑に落ちないだったら調べようとする．
# 20220323  
```
s = ''.join(filter(str.isalnum, s))
```
文字列sの中の数字と英字だけ残す．

# 20220313  
## 呟き  
```
for i,a in enumerate(si):
```
LeetCodeでPythonのenumerateの使い方をノーヒントで使えたけど，
また新しいやつを見つけた↓
```
for a,b,c,d in combinations(nums,4):
    if a+b+c==d: ans +=1
```  
面白そう，いつ使えるようになりたい．
深掘りしてみたら，
```
for indices in permutations(range(n), r):
```  
こんなコードもあったな。。。
# 20220307  
## リストのソートにキーを指定する．  
```
from operator import itemgetter 

before = [[3, '2ch', 'NHK Eテレ'], [1, '8ch', 'フジ'], [2, '4ch', '日テレ'] ]
after = sorted(before, key=itemgetter(1))

print('before: ', before)
print('after : ', after)
```
# 20211129 
## 文字列を逆順にする  
   調べたところ，現在Pythonが持っている関数の中，逆順にできるのはリストだけなので，  
   文字列を逆順にする際には，まずリストに変換してから，逆順にし，また文字列に戻せばいい．
## 例  
Example 1:
```
Input: s = "Let's take LeetCode contest"
Output: "s'teL ekat edoCteeL tsetnoc"
```
Answer:
```
class Solution:
    def reverseWords(self, s: str) -> str:
        a = s.split(' ')
        for i in range(len(a)):
            a[i] = ''.join(reversed(list(a[i])))
        return ' '.join(a)
```
# 1309. Decrypt String from Alphabet to Integer Mapping  
## 問題解説  
   要は26個のアルファベットの前九個`'a'~'i'`は`'1'~'9'`と書く，  
   十個目からは二桁になるので，`'j'~'z'`は`'10#'~'26#'`と書く．  
## 腑に落ちない理由  
   何でもかんでも`replace`!  
## 自回答  
   ```
   class Solution:
       def freqAlphabets(self, s: str) -> str:
           a= []
           alp = 'jklmnopqrstuvwxyzabcdefghi'
           j = 10
           for i in range(17):           
               a.append(str(j)+'#')
               j = j + 1
           j = 1
           for i in range(9):
               a.append(str(j))
               j = j + 1
           for i in range(len(a)):
               s = s.replace(a[i],alp[i])
           return s
   ```
## 他人回答  
```
class Solution:
    def freqAlphabets(self, s: str) -> str:
        letters = "abcdefghijklmnopqrstuvwxyz"
        result = ''
        i = len(s) - 1
        while i >= 0:
            if s[i] == '#':
                index = int(s[i-2:i]) - 1
                result += letters[index]
                i -= 3
            else:
                index = int(s[i]) - 1
                result += letters[index]
                i -= 1
        return result[::-1]
```
***

# 前バージョン（廃止）↓
## 1.Two Sum  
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

* 938 Range Sum of BST