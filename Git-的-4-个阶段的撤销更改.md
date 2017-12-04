![git operate flow](https://github.com/zhangwei22/wiki-resource/blob/master/blogs/git-reset/git01.png)
虽然git诞生距今已有12年之久，网上各种关于git的介绍文章数不胜数，但是依然有很多人（包括我自己在内）对于它的功能不能完全掌握。以下的介绍只是基于我个人对于git的理解，并且可能生编硬造了一些不完全符合git说法的词语。目的只是为了让git通俗化，使初学者也能大概了解如何快速上手git。同时，下面所有讨论，我们都假设只使用一个分支，也就是主分支master的情况，虽然这种作法并不符合git规范，但是现实情况中绝大部分用户是直接在master分支上进行工作的，所以在这里我们不去引入更加复杂的各种分支的情况，也不涉及标签tag的操作，只讲在最简单的主分支上如何回退。   
### 基本概念   
#### 3个步骤   
![threadBaseStep](https://github.com/zhangwei22/wiki-resource/blob/master/blogs/git-reset/git02.png)
正常情况下，我们的工作流就是3个步骤，对应上图中的3个箭头线：   
```
git add .
git commit -m "comment"
git push
```