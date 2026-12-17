# leetcode 

## 数组

### 704.二分法查找
```
给定一个 n 个元素有序的（升序）整型数组 nums 和一个目标值 target  ，写一个函数搜索 nums 中的 target，如果 target 存在返回下标，否则返回 -1。

你必须编写一个具有 O(log n) 时间复杂度的算法。


示例 1:

输入: nums = [-1,0,3,5,9,12], target = 9
输出: 4
解释: 9 出现在 nums 中并且下标为 4
示例 2:

输入: nums = [-1,0,3,5,9,12], target = 2
输出: -1
解释: 2 不存在 nums 中因此返回 -1
 

提示：

你可以假设 nums 中的所有元素是不重复的。
n 将在 [1, 10000]之间。
nums 的每个元素都将在 [-9999, 9999]之间。
```

```go
func search(nums []int, target int) int {

    // 左闭右闭
    left, right := 0, len(nums)-1
    for {
        middle := (left + right) / 2
        if left <= right {
            if nums[middle] > target {
                right = middle - 1
            } else if nums[middle] < target {
                left = middle + 1 
            } else {
                return middle
            }
        } else {
            break
        }
    }
    return -1
}
```

### 27.移除元素
```
给你一个数组 nums 和一个值 val，你需要 原地 移除所有数值等于 val 的元素，并返回移除后数组的新长度。

不要使用额外的数组空间，你必须仅使用 O(1) 额外空间并原地修改输入数组。

元素的顺序可以改变。你不需要考虑数组中超出新长度后面的元素。

示例 1: 给定 nums = [3,2,2,3], val = 3, 函数应该返回新的长度 2, 并且 nums 中的前两个元素均为 2。 你不需要考虑数组中超出新长度后面的元素。

示例 2: 给定 nums = [0,1,2,2,3,0,4,2], val = 2, 函数应该返回新的长度 5, 并且 nums 中的前五个元素为 0, 1, 3, 0, 4。
```

```go
func removeElement(nums []int, val int) int {
    // 快慢指针进行解决，时间复杂度只有O(n)
    fast, slow := 0, 0
    for ; fast < len(nums); fast++ {
        if nums[fast] != val {
            nums[slow] = nums[fast]
            slow++
        }
    }  
    return slow
} 
```

### 977.有序数组的平方
```
给你一个按 非递减顺序 排序的整数数组 nums，返回 每个数字的平方 组成的新数组，要求也按 非递减顺序 排序。

示例 1：

输入：nums = [-4,-1,0,3,10]
输出：[0,1,9,16,100]
解释：平方后，数组变为 [16,1,0,9,100]，排序后，数组变为 [0,1,9,16,100]
示例 2：

输入：nums = [-7,-3,2,3,11]
输出：[4,9,9,49,121]
```

```go
func sortedSquares(nums []int) []int {

    // 使用双指针，时间复杂度只有O(n)
    k := len(nums) - 1
    res := make([]int, len(nums))
    for i,j := 0,len(nums)-1; i <= j; {
        if nums[i] * nums[i] < nums[j] * nums[j] {
            res[k] = nums[j] * nums[j]
            j--
        } else {
            res[k] = nums[i] * nums[i]
            i++
        }
        k--
    }

    return res
}
```

### 209.长度最小的子数组
```
给定一个含有 n 个正整数的数组和一个正整数 s ，找出该数组中满足其和 ≥ s 的长度最小的 连续 子数组，并返回其长度。如果不存在符合条件的子数组，返回 0。

示例：

输入：s = 7, nums = [2,3,1,2,4,3]
输出：2
解释：子数组 [4,3] 是该条件下的长度最小的子数组。
提示：

1 <= target <= 10^9
1 <= nums.length <= 10^5
1 <= nums[i] <= 10^5
```

```go
func minSubArrayLen(target int, nums []int) int {

    // 滑动窗口
    result := len(nums)+1
    i := 0
    var max int
    for j := 0; j <= len(nums)-1; j++ {
        max = max + nums[j]
        for max >= target {
            if j-i+1 < result {
                result = j-i+1
            }
            max = max - nums[i]
            i++
        }
    }
    if result == len(nums)+1{
        return 0
    }
    return result
}
```

### 59.螺旋矩阵II
```
给定一个正整数 n，生成一个包含 1 到 n^2 所有元素，且元素按顺时针顺序螺旋排列的正方形矩阵。

示例:

输入: 3 输出: [ [ 1, 2, 3 ], [ 8, 9, 4 ], [ 7, 6, 5 ] ]
```

```go
func generateMatrix(n int) [][]int {
    
    startX, startY := 0, 0
    i, j := 0, 0
    offset := 1 
    num := 1
    numbers := make([][]int, n)
    for i := range numbers {
        numbers[i] = make([]int, n)
    }
    for l := 0; l < n/2; l++ {
        for j = startY; j < n-offset; j++ {
            numbers[startX][j] = num
            num++
        }
        for i = startX; i < n-offset; i++ {
            numbers[i][j] = num
            num++
        }
        for ; j > offset-1; j-- {
            numbers[i][j] = num
            num++
        }
        for ; i > offset-1; i-- {
            numbers[i][j] = num
            num++
        }
        offset++
        startX++
        startY++
    }
    if n % 2 != 0 {
        numbers[n/2][n/2] = n * n
    }
    return numbers
}
```

## 链表
### 203.移除链表元素
```
题意：删除链表中等于给定值 val 的所有节点。

示例 1： 输入：head = [1,2,6,3,4,5,6], val = 6 输出：[1,2,3,4,5]

示例 2： 输入：head = [], val = 1 输出：[]

示例 3： 输入：head = [7,7,7,7], val = 7 输出：[]
```

```go
/**
 * Definition for singly-linked list.
 * type ListNode struct {
 *     Val int
 *     Next *ListNode
 * }
 */
func removeElements(head *ListNode, val int) *ListNode {
    
    for head != nil && head.Val == val {
        head = head.Next
    }

    node := head
    for node != nil && node.Next != nil {
        if node.Next.Val == val {
            node.Next = node.Next.Next
        } else {
            node = node.Next
        }
    }

    return head
}
```

### 707.设计链表
```
题意：

在链表类中实现这些功能：
get(index)：获取链表中第 index 个节点的值。如果索引无效，则返回-1。
addAtHead(val)：在链表的第一个元素之前添加一个值为 val 的节点。插入后，新节点将成为链表的第一个节点。
addAtTail(val)：将值为 val 的节点追加到链表的最后一个元素。
addAtIndex(index,val)：在链表中的第 index 个节点之前添加值为 val  的节点。如果 index 等于链表的长度，则该节点将附加到链表的末尾。如果 index 大于链表长度，则不会插入节点。如果index小于0，则在头部插入节点。
deleteAtIndex(index)：如果索引 index 有效，则删除链表中的第 index 个节点。
```

```go
type SingleNode struct {
    Val  int
    Next *SingleNode
}

type MyLinkedList struct {
    dummyHead *SingleNode
    Size      int
}


func Constructor() MyLinkedList {
    node := &SingleNode{
        Val : -999, 
        Next: nil,
    }

    return MyLinkedList{
        dummyHead: node,
        Size     : 0,
    }
}


func (this *MyLinkedList) Get(index int) int {
    if this == nil || index < 0 || index >= this.Size {
        return -1
    }

    cur := this.dummyHead.Next
    for i := 0; i < index; i++ {
        cur = cur.Next
    }

    return cur.Val
}


func (this *MyLinkedList) AddAtHead(val int)  {

    newNode := &SingleNode{Val: val}
    newNode.Next = this.dummyHead.Next
    this.dummyHead.Next = newNode
    this.Size++
}


func (this *MyLinkedList) AddAtTail(val int)  {
    newNode := &SingleNode{Val: val}
    cur := this.dummyHead
    for cur.Next != nil {
        cur = cur.Next
    }

    cur.Next = newNode
    this.Size++
}


func (this *MyLinkedList) AddAtIndex(index int, val int)  {
    if index < 0 {
        index = 0
    } else if index > this.Size {
        return
    }
    newNode := &SingleNode{Val: val}
    cur := this.dummyHead
    for i := 0; i < index; i++ {
        cur = cur.Next
    }

    newNode.Next = cur.Next
    cur.Next = newNode
    this.Size++
}


func (this *MyLinkedList) DeleteAtIndex(index int)  {
    if index < 0 || index >= this.Size {
        return
    }
    cur := this.dummyHead
    for i := 0; i < index; i++ {
        cur = cur.Next
    }
    if cur.Next != nil {
        cur.Next = cur.Next.Next
    }
    this.Size--
}


/**
 * Your MyLinkedList object will be instantiated and called as such:
 * obj := Constructor();
 * param_1 := obj.Get(index);
 * obj.AddAtHead(val);
 * obj.AddAtTail(val);
 * obj.AddAtIndex(index,val);
 * obj.DeleteAtIndex(index);
 */
```

```
题意：反转一个单链表。

示例: 输入: 1->2->3->4->5->NULL 输出: 5->4->3->2->1->NULL
```
```go
/**
 * Definition for singly-linked list.
 * type ListNode struct {
 *     Val int
 *     Next *ListNode
 * }
 */
func reverseList(head *ListNode) *ListNode {
    // 使用双指针法
    cur := head
    var pre *ListNode
    var tmp *ListNode
    for cur != nil {
        tmp = cur.Next
        cur.Next = pre
        pre = cur
        cur = tmp
    }

    return pre
}
```

### 19.删除链表的倒数第N个节点
```
给你一个链表，删除链表的倒数第 n 个结点，并且返回链表的头结点。
输入：head = [1,2,3,4,5], n = 2 输出：[1,2,3,5]

示例 2：

输入：head = [1], n = 1 输出：[]

示例 3：

输入：head = [1,2], n = 1 输出：[1]
```
```go
/**
 * Definition for singly-linked list.
 * type ListNode struct {
 *     Val int
 *     Next *ListNode
 * }
 */
func removeNthFromEnd(head *ListNode, n int) *ListNode {
    
    // 虚拟头节点
    dummyHead := ListNode{
        Val: 999,
        Next: head,
    }

    fast, slow := &dummyHead, &dummyHead
    for i := 0; i <= n; i++ {
        fast = fast.Next
    }

    for fast != nil {
        fast = fast.Next
        slow = slow.Next
    }

    slow.Next = slow.Next.Next
    return dummyHead.Next
}
```

### 面试题 02.07. 链表相交
```go
/**
 * Definition for singly-linked list.
 * type ListNode struct {
 *     Val int
 *     Next *ListNode
 * }
 */
func getIntersectionNode(headA, headB *ListNode) *ListNode {
    
    l1, l2 := headA, headB
    for l1 != l2 {
        if l1 != nil {
            l1 = l1.Next
        } else {
            l1 = headB
        }

        if l2 != nil {
            l2 = l2.Next
        } else {
            l2 = headA
        }
    }

    return l1
}
```

### 142. 环形链表 II
[题目链接](https://leetcode.cn/problems/linked-list-cycle-ii/description/ "题目链接")
```go
/**
 * Definition for singly-linked list.
 * type ListNode struct {
 *     Val int
 *     Next *ListNode
 * }
 */
func detectCycle(head *ListNode) *ListNode {
    
    // 使用快慢指针实现
    fast := head
    slow := head
    for fast != nil && fast.Next != nil && fast.Next.Next != nil{
        fast = fast.Next.Next
        slow = slow.Next
        if fast == slow {
            index1 := fast
            index2 := head
            for index1 != index2 {
                index1 = index1.Next
                index2 = index2.Next
            }
            return index1
        }
    }
    return nil
}
```

## 哈希表
### 242.有效的字母异位词
```
给定两个字符串 s 和 t ，编写一个函数来判断 t 是否是 s 的字母异位词。

示例 1: 输入: s = "anagram", t = "nagaram" 输出: true

示例 2: 输入: s = "rat", t = "car" 输出: false

说明: 你可以假设字符串只包含小写字母
```

```go
func isAnagram(s string, t string) bool {
    
    // 使用 哈希表 解决
    m := make(map[rune]int, 26)

    for _, i := range s {
        m[i] = m[i]+1
    }
    for _, i := range t {
        m[i] = m[i]-1
    }
    for _, v := range m {
        if v != 0 {
            return false
        } 
    }

    return true
}
```

### 349. 两个数组的交集
[题目链接](https://leetcode.cn/problems/intersection-of-two-arrays/description/ "题目链接")

```go
package main

func intersection(nums1 []int, nums2 []int) []int {
    result := make([]int, 0)
    res := make(map[int]struct{})
    set := make(map[int]struct{})

    for _, i := range nums1 {
        set[i] = struct{}{}
    }

    for _, j := range nums2 {
        if _, ok := set[j]; ok {
            res[j] = struct{}{}
        }
    }

    for i, _ := range res {
        result = append(result, i)
    }
    return result
}
```

### 202. 快乐数
[题目链接](https://leetcode.cn/problems/happy-number/description/ "题目链接")

```go
func isHappy(n int) bool {
    m := make(map[int]bool)
    for n != 1 && !m[n] {
        m[n] = true
        n = getSum(n)
    }
    return n == 1
}

func getSum(n int) int {
    sum := 0
    for n > 0 {
        sum += (n % 10) * (n % 10)
        n = n / 10
    }
    return sum
}
```

### 1. 两数之和
[题目链接](https://leetcode.cn/problems/two-sum/description/ "题目链接")

```go
func twoSum(nums []int, target int) []int {

    // 对于这种需要检验元素是否出现过，可以第一时间想到哈希集合
    var res []int
    set := make(map[int]int)
    for i := 0; i < len(nums); i++ {
        j := target - nums[i]
        if _, ok := set[j]; !ok {
            set[nums[i]] = i
        } else {
            res = append(res, i, set[j])
        }
    }
    return res
}
```

### 454. 四数相加II
[题目链接](https://leetcode.cn/problems/4sum-ii/description/ "题目链接")

```go
func fourSumCount(nums1 []int, nums2 []int, nums3 []int, nums4 []int) int {

    var count int
    
    // 使用map解决
    set := make(map[int]int)
    for i := 0; i < len(nums1); i++ {
        for j := 0; j < len(nums2); j ++ {
            ab := nums1[i] + nums2[j]
            if _, ok := set[ab]; !ok {
                set[ab] = 1
            } else {
                set[ab] = set[ab] + 1
            }
        }
    }

    // 遍历cd数组
    for i := 0; i < len(nums3); i++ {
        for j := 0; j < len(nums4); j++ {
            need := 0 - nums3[i] - nums4[j]
            if _, ok := set[need]; ok {
                count = count + set[need]
            }
        }
    }

    return count
}
```

### 383. 赎金信
[题目链接](https://leetcode.cn/problems/ransom-note/description/ "题目链接")

```go
func canConstruct(ransomNote string, magazine string) bool {

    // 使用 map 解决
    sMap := make(map[byte]int)

    for i := 0; i < len(magazine); i++ {
        if _, ok := sMap[magazine[i]]; !ok {
            sMap[magazine[i]] = 1
        } else {
            sMap[magazine[i]]++
        }
    }

    for i := 0; i < len(ransomNote); i++ {
        if _, ok := sMap[ransomNote[i]]; !ok {
            return false
        } else {
            if sMap[ransomNote[i]] > 0 {
                sMap[ransomNote[i]]-- 
            } else {
                return false
            }
        }
    }
    
    return true
}
```

### 15. 三数之和
[题目链接](https://leetcode.cn/problems/3sum/description/ "题目链接")

```go
func threeSum(nums []int) [][]int {
    
    // 使用双指针法进行解决
    result := make([][]int, 0)

    var left, right int
    // 对数组进行排序
    sort.Ints(nums)
    for i := 0; i < len(nums); i++ {
        if nums[i] > 0 {
            return result
        }
        if i > 0 && nums[i] == nums[i-1] {
            continue
        }

        left = i+1  
        right = len(nums)-1
        for left < right {
            if nums[i] + nums[left] + nums[right] > 0 {
                right--
            } else if nums[i] + nums[left] + nums[right] < 0 {
                left++
            } else {
                // 关键点：找到三元组之后先将a,b,c去重
                result = append(result, []int{nums[i], nums[left], nums[right]})
                for left < right && nums[left] == nums[left+1] {
                    left++
                }
                for left < right && nums[right] == nums[right-1] {
                    right--
                }
                // 去重之后，还需要再次将left right 向后移动一位，因为现在left和right指向和三元组一样的值
                left++
                right--
            }
        } 
    }

    return result
}
```


### 18. 四数之和
[题目链接](https://leetcode.cn/problems/4sum/description/ "题目链接")

```go
func fourSum(nums []int, target int) [][]int {

    // 使用双指针法，比起三数之和的区别就是多加了一层for循环
    res := make([][]int, 0)
    // 排序
    sort.Ints(nums)

    var left, right int
    for k := 0; k < len(nums); k++ {
        if nums[k] > target && (nums[k] >= 0 || target >= 0) {
            return res
        }
        if k != 0 && nums[k] == nums[k-1] {
            continue
        }

        for i := k+1; i < len(nums); i++ {
            if i != k+1 && nums[i] == nums[i-1] {
                continue
            }
            left = i+1
            right = len(nums)-1
            for left < right {
                if nums[k]+nums[i]+nums[left]+nums[right] == target {
                    res = append(res, []int{nums[k],nums[i],nums[left],nums[right]})
                    for left < right && nums[left] == nums[left+1] {
                        left++
                    }
                    for left < right && nums[right] == nums[right-1] {
                        right--
                    }
                    left++
                    right--
                } else if nums[k]+nums[i]+nums[left]+nums[right] > target {
                    right--
                } else {
                    left++
                }
            }
        }
    }

    return res
}
```

## 字符串
### 344. 反转字符串
[题目链接](https://leetcode.cn/problems/reverse-string/description/ "题目链接")
```go
func reverseString(s []byte)  {

    // string 本质上是一个 unicode 数组，我们可以使用双指针法实现

    i, j := 0, len(s)-1
    for  i < j {
        s[i], s[j] = s[j], s[i]
        i++
        j--
    }
}
```

### 541. 反转字符串 II
[题目链接](https://leetcode.cn/problems/reverse-string-ii/description/ "题目链接")
```go
func reverseStr(s string, k int) string {

    b := []byte(s)

    for i := 0; i < len(b); i += 2 * k {
        // 如果剩余小于k个，则将剩余字符全部反转
        if i + k <= len(b) {
            reverse(b[i:i+k])
        } else {
            reverse(b[i:len(b)])
        }
    }

    return string(b)
}

func reverse(b []byte) {
    i, j := 0, len(b)-1

    for i < j {
        b[i], b[j] = b[j], b[i]
        i++
        j--
    }
}
```

### 151.反转字符串中的单词
[题目链接](https://leetcode.cn/problems/reverse-words-in-a-string/description/ "题目链接")
```go
func reverseWords(s string) string {

    // 分为3部分
    // 1.去掉冗余空格（快，慢指针）
    ss := []byte(s)
    fast, slow := 0, 0
    // 去掉头部空格
    for len(ss) > 0 && fast < len(ss) && ss[fast] == ' ' {
        fast++
    } 
 
    // 去掉中间的冗余空格
    for ; fast < len(ss) ; fast++ {
        if fast - 1 > 0 && ss[fast] == ss[fast-1] && ss[fast] == ' ' {
            continue
        } 
        ss[slow] = ss[fast]
        slow++
    }

    // 去掉结尾空格
    if slow - 1 > 0 && ss[slow-1] ==  ' ' {
        ss = ss[:slow-1]
    } else {
        ss = ss[:slow]
    }
    // 2.反转整个字符串
    reverse(ss)
    // 3.挨个反战字符串中的每个单词
    i := 0
    for i < len(ss) {
        j := i
        for ; j < len(ss) && ss[j] != ' '; j++ {
        }
        reverse(ss[i:j])
        i = j
        i++
    }

    return string(ss)
}

func reverse(b []byte) {
    l := 0
    r := len(b)-1
    for l < r {
        b[l], b[r] = b[r], b[l]
        l++
        r--
    }
}
```

### 28. 实现 strStr()
[题目链接](https://leetcode.cn/problems/find-the-index-of-the-first-occurrence-in-a-string/description/ "题目链接")
```go
func strStr(haystack string, needle string) int {
    n := len(needle)
    if n == 0 {
        return 0
    }
    // 模式串的指针
    j := 0
    // 获取next数组
    next := make([]int, n)
    getNext(next, needle)
    // i 匹配串的指针
    for i := 0; i < len(haystack); i++ {
        for j > 0 && needle[j] != haystack[i] {
            j = next[j-1]   // 会退到j的前一位
        }
        if needle[j] == haystack[i] {
            j++
        }

        if j == n {
            return i - n + 1
        }
    }

    return -1
}

// 使用 kmp 算法
// 获取next数组
func getNext(next []int, s string) {
    j := 0
    next[0] = 0
    for i := 1; i < len(s); i++ {
        for j > 0 && s[i] != s[j] {
            j = next[j-1]
        }
        if s[i] == s[j] {
            j++
        }
        next[i] = j
    }
}
```

## 栈与队列
### 用栈实现队列
[题目链接](https://leetcode.cn/problems/implement-queue-using-stacks/description/ "题目链接")
```python
class MyQueue:

    # 使用两个栈实现队列，1个输出栈 1个输入栈
    # 初始化
    def __init__(self):
        """
        in 主要负责 push, out 负责 pop
        """
        self.stack_in = []
        self.stack_out = []
        
    # 入队列
    def push(self, x: int) -> None:
        self.stack_in.append(x)
        

    # 出队列
    def pop(self) -> int:
        if self.empty():
            return None
        
        if self.stack_out:
            return self.stack_out.pop()
        else:
            for i in range(len(self.stack_in)):
                self.stack_out.append(self.stack_in.pop())
            return self.stack_out.pop()

    # 获取队列首位元素
    def peek(self) -> int:
        aws = self.pop()
        self.stack_out.append(aws)
        return aws

    # 确认队列是否为空
    def empty(self) -> bool:
        return not (self.stack_in or self.stack_out)

        


# Your MyQueue object will be instantiated and called as such:
# obj = MyQueue()
# obj.push(x)
# param_2 = obj.pop()
# param_3 = obj.peek()
# param_4 = obj.empty()
```

### 225. 用队列实现栈
[题目链接](https://leetcode.cn/problems/implement-stack-using-queues/description/ "题目链接")
```python
from collections import deque

class MyStack:

    # 使用一个栈实现队列
    def __init__(self):
        self.que = deque()

    # 入栈
    def push(self, x: int) -> None:
        self.que.append(x)

    # 出栈
    def pop(self) -> int:
        if self.empty():
            return None
        for i in range(len(self.que)-1):
            self.que.append(self.que.popleft())
        return self.que.popleft()

    def top(self) -> int:
        if self.empty():
            return None
        for i in range(len(self.que)-1):
            self.que.append(self.que.popleft())
        tme = self.que.popleft()
        self.que.append(tme)
        return tme

    def empty(self) -> bool:
        return not self.que
        


# Your MyStack object will be instantiated and called as such:
# obj = MyStack()
# obj.push(x)
# param_2 = obj.pop()
# param_3 = obj.top()
# param_4 = obj.empty()
```

### 20. 有效的括号
```python
class Solution:
    def isValid(self, s: str) -> bool:

        # 使用栈
        stack = []

        for item in s:
            if item == "(":
                stack.append(")")
            elif item == "{":
                stack.append("}")
            elif item == "[":
                stack.append("]")
            elif not stack or stack[-1] != item:
                return False
            else:
                stack.pop()
    
        return True if not stack else False
```

### 1047. 删除字符串中的所有相邻重复项
[题目链接](https://leetcode.cn/problems/remove-all-adjacent-duplicates-in-string/description/ "题目链接")
```python
class Solution:
    def removeDuplicates(self, s: str) -> str:
        # 使用栈匹配重复字符
        stack = list()
        for item in s:
            if stack and stack[-1] == item:
                stack.pop()
            else:
                stack.append(item)
        
        return "".join(stack)
```

### 150. 逆波兰表达式求值
[题目链接](https://leetcode.cn/problems/evaluate-reverse-polish-notation/description/ "题目链接")
```go
func evalRPN(tokens []string) int {
    
    // 使用栈解决
    stack := []int{}

    for _, token := range tokens {
        val, err := strconv.Atoi(token)

        if err == nil {
            stack = append(stack, val)
        } else {
            num1, num2 := stack[len(stack)-2], stack[len(stack)-1]
            stack = stack[:len(stack)-2]
            switch token {
                case "+":
                    stack = append(stack, num1+num2)
                case "-":
                    stack = append(stack, num1-num2)
                case "*":
                    stack = append(stack, num1*num2)
                case "/":
                    stack = append(stack, num1/num2)
            }
        }
    }

    return stack[0]
}
```

### 239. 滑动窗口最大值
[题目链接](https://leetcode.cn/problems/sliding-window-maximum/description/ "题目链接")
```go
func maxSlidingWindow(nums []int, k int) []int {    
    // 使用单调队列解决
    mQ := NewMQueue()
    list := []int{}
    // 将前k位元素推入到队列中
    for i := 0; i < k; i++ {
        mQ.Push(nums[i])
    }
    // 获取对头元素
    num := mQ.From()
    list = append(list, num)

    for i := k; i < len(nums); i++ {
        mQ.Pop(nums[i-k])
        mQ.Push(nums[i])
        num := mQ.From()
        list = append(list, num)
    }

    return list
}

type MQueue struct{
    Queue []int
}

// 单调队列构造函数
func NewMQueue() *MQueue{
    return &MQueue{
        Queue: make([]int, 0),
    }
}

// 判断队列是否为空
func (m *MQueue) Empty() bool {
    return len(m.Queue) == 0
}

// 获取队头元素
func (m *MQueue) From() int {
    return m.Queue[0]
}

// pop弹出队头元素
func (m *MQueue) Pop(val int) {
    if !m.Empty() && val == m.Queue[0] {
        m.Queue = m.Queue[1:len(m.Queue)]
    }
}

// push推入队尾元素
func (m *MQueue) Push(val int) {
    for !m.Empty() && val > m.Queue[len(m.Queue)-1] {
        // 删掉队尾元素
        m.Queue = m.Queue[:len(m.Queue)-1]
    }
    // 推入新元素
    m.Queue = append(m.Queue, val)
}

```

### 347.前 K 个高频元素
[题目链接](https://leetcode.cn/problems/top-k-frequent-elements/description/ "题目链接")
```go
func topKFrequent(nums []int, k int) []int {
    
    // golang中使用 map 实现比较简单
    kNums := []int{}
    kMap := map[int]int{}
    for _,item := range nums {
        kMap[item]++
    }
    for k, _ := range kMap {
        kNums = append(kNums, k)
    }

    // 这里排序其实相当于优先级队列的作用，该题可以使用维护一个小顶堆进行实现
    sort.Slice(kNums,func (a,b int)bool{
        return kMap[kNums[a]]>kMap[kNums[b]]
    })

    return kNums[:k]
}
```
