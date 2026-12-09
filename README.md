# Wildcard-Matching
Wildcard Matching 
class Solution:
    def isMatch(self, s, p):
        i, j = 0, 0
        st = -1
        mk = -1
        while i < len(s):
            if j < len(p):
                if p[j] == '?':
                    i += 1
                    j += 1
                    continue
                if p[j] == s[i]:
                    i += 1
                    j += 1
                    continue
                if p[j] == '*':
                    st = j
                    mk = i
                    j += 1
                    continue
            if st != -1:
                j = st + 1
                mk += 1
                i = mk
                continue
            return False
        while j < len(p):
            if p[j] != '*':
                break
            j += 1
        return j == len(p)