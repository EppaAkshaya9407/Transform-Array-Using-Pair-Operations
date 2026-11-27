# Transform-Array-Using-Pair-Operations
class Solution:
    def canTransform(self, source: list[int], target: list[int]) -> bool:
        if sum(source)==sum(target) and len(source)==len(target):
            return True
        return False
