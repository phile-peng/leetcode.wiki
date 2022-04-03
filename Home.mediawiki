78 子集
给你一个整数数组 nums ，数组中的元素 互不相同 。返回该数组所有可能的子集（幂集）。

解集 不能 包含重复的子集。你可以按 任意顺序 返回解集。
输入：nums = [1,2,3]
输出：[[],[1],[2],[1,2],[3],[1,3],[2,3],[1,2,3]]

`class Solution:
    def subsets(self, nums: List[int]) -> List[List[int]]:
        #遍历数组，对于数组的每一个元素，每一步都向输出子集中所有子集添加这个整数，并生成新的子集
        result = [[]]
        for i in nums:
            result += [ [i]+a  for a in result]
        return result`


77 组合
给定两个整数 n 和 k，返回范围 [1, n] 中所有可能的 k 个数的组合。

你可以按 任何顺序 返回答案。