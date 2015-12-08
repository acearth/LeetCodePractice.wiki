One line solution mostly are from Leetcode discuss. Just for fun and get a glance to powerful Ruby.

1. First Bad Version
`def group_anagrams(strs)`
  `strs.group_by{|str| str.chars.sort}.values.map(&:sort)    `
`end`
2. [Group anagrams](https://github.com/acearth/LeetCodePractice/blob/master/group_anagrams.rb)