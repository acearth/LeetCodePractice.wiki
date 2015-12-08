One line solution mostly are from Leetcode discuss. Just for fun and get a glance to powerful Ruby.

No.1  [First Bad Version](https://github.com/acearth/LeetCodePractice/blob/master/first_bad_version.rb)

No.2 [Group anagrams](def group_anagrams(strs)   strs.group_by{|str| str.chars.sort}.values.map(&:sort)     end)