rehash的过程如下：
1. 把现在的数据move到old_table。
2. malloc一个新数组给到m_entries。
3. 调用build_tree在这个数组上构建一颗完美平衡二叉树，root节点的下标给到m_root。
4. old_table里的每一个元素插入到新表中
5. 