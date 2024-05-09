[Tree (data structure)](https://en.wikipedia.org/wiki/Tree_(data_structure))

**1. Tree Node Definition:**
```kotlin
class TreeNode(var value: Int) {
    var left: TreeNode? = null
    var right: TreeNode? = null
}
```

**2. Insertion:**
```kotlin
fun insert(root: TreeNode?, value: Int): TreeNode {
    if (root == null) {
        return TreeNode(value)
    }
    if (value < root.value) {
        root.left = insert(root.left, value)
    } else {
        root.right = insert(root.right, value)
    }
    return root
}
```

**3. Search:**
```kotlin
fun search(root: TreeNode?, value: Int): Boolean {
    if (root == null) {
        return false
    }
    if (root.value == value) {
        return true
    }
    return if (value < root.value) {
        search(root.left, value)
    } else {
        search(root.right, value)
    }
}
```

**4. Deletion:**
```kotlin
fun delete(root: TreeNode?, value: Int): TreeNode? {
    if (root == null) return root

    if (value < root.value) {
        root.left = delete(root.left, value)
    } else if (value > root.value) {
        root.right = delete(root.right, value)
    } else {
        if (root.left == null) return root.right
        else if (root.right == null) return root.left

        root.value = minValue(root.right!!)
        root.right = delete(root.right, root.value)
    }
    return root
}

fun minValue(node: TreeNode): Int {
    var current = node
    while (current.left != null) {
        current = current.left!!
    }
    return current.value
}
```

**5. Traversal (In-order):**
```kotlin
fun inorderTraversal(root: TreeNode?) {
    if (root != null) {
        inorderTraversal(root.left)
        print("${root.value} ")
        inorderTraversal(root.right)
    }
}
```

**6. Traversal (Pre-order):**
```kotlin
fun preorderTraversal(root: TreeNode?) {
    if (root != null) {
        print("${root.value} ")
        preorderTraversal(root.left)
        preorderTraversal(root.right)
    }
}
```

**7. Traversal (Post-order):**
```kotlin
fun postorderTraversal(root: TreeNode?) {
    if (root != null) {
        postorderTraversal(root.left)
        postorderTraversal(root.right)
        print("${root.value} ")
    }
}
```
**8. Height of Tree:**
```kotlin
fun height(root: TreeNode?): Int {
    if (root == null) return -1
    return maxOf(height(root.left), height(root.right)) + 1
}
```

**9. Minimum Value in Tree:**
```kotlin
fun minValue(root: TreeNode?): Int {
    var current = root
    while (current?.left != null) {
        current = current.left
    }
    return current!!.value
}

```

**10. Maximum Value in Tree:**
```kotlin
fun maxValue(root: TreeNode?): Int {
    var current = root
    while (current?.right != null) {
        current = current.right
    }
    return current!!.value
}

```

**11. Number of Nodes:**
```kotlin
fun countNodes(root: TreeNode?): Int {
    if (root == null) return 0
    return 1 + countNodes(root.left) + countNodes(root.right)
}

```

**12. Check if Binary Tree is Balanced:**
```kotlin
fun isBalanced(root: TreeNode?): Boolean {
    return checkHeight(root) != Int.MIN_VALUE
}

fun checkHeight(root: TreeNode?): Int {
    if (root == null) return -1

    val leftHeight = checkHeight(root.left)
    if (leftHeight == Int.MIN_VALUE) return Int.MIN_VALUE

    val rightHeight = checkHeight(root.right)
    if (rightHeight == Int.MIN_VALUE) return Int.MIN_VALUE

    val heightDiff = abs(leftHeight - rightHeight)
    return if (heightDiff > 1) Int.MIN_VALUE else maxOf(leftHeight, rightHeight) + 1
}

```

**13. Check if Binary Tree is Full:**
```kotlin
fun isFullTree(root: TreeNode?): Boolean {
    if (root == null) return true
    if (root.left == null && root.right == null) return true
    return root.left != null && root.right != null && isFullTree(root.left) && isFullTree(root.right)
}
```

**14. Check if Binary Tree is Perfect:**
```kotlin
fun isPerfectTree(root: TreeNode?, height: Int, level: Int = 0): Boolean {
    if (root == null) return true
    if (root.left == null && root.right == null) return height == level + 1
    if (root.left == null || root.right == null) return false
    return isPerfectTree(root.left, height, level + 1) && isPerfectTree(root.right, height, level + 1)
}
```

**15. Check if Binary Tree is Complete:**
```kotlin
fun isCompleteTree(root: TreeNode?): Boolean {
    if (root == null) return true

    val queue = ArrayDeque<TreeNode?>()
    queue.add(root)
    var flag = false

    while (queue.isNotEmpty()) {
        val node = queue.removeFirst()
        if (node == null) {
            flag = true
        } else {
            if (flag) return false
            queue.add(node.left)
            queue.add(node.right)
        }
    }
    return true
}

```

**16. Mirror a Binary Tree:**
```kotlin
fun mirror(root: TreeNode?) {
    if (root == null) return
    val temp = root.left
    root.left = root.right
    root.right = temp
    mirror(root.left)
    mirror(root.right)
}

```

**17. Check if Two Trees are Identical:**
```kotlin
fun areIdentical(root1: TreeNode?, root2: TreeNode?): Boolean {
    if (root1 == null && root2 == null) return true
    if (root1 == null || root2 == null) return false
    return root1.value == root2.value && areIdentical(root1.left, root2.left) && areIdentical(root1.right, root2.right)
}

```

**18. Check if Two Trees are Isomorphic:**
```kotlin
fun areIsomorphic(root1: TreeNode?, root2: TreeNode?): Boolean {
    if (root1 == null && root2 == null) return true
    if (root1 == null || root2 == null) return false
    if (root1.value != root2.value) return false

    return (areIsomorphic(root1.left, root2.left) && areIsomorphic(root1.right, root2.right)) ||
            (areIsomorphic(root1.left, root2.right) && areIsomorphic(root1.right, root2.left))
}

```

**19. Check if a Binary Tree is a Subtree of Another Binary Tree:**
```kotlin
fun isSubtree(tree: TreeNode?, subtree: TreeNode?): Boolean {
    if (subtree == null) return true
    if (tree == null) return false
    if (areIdentical(tree, subtree)) return true
    return isSubtree(tree.left, subtree) || isSubtree(tree.right, subtree)
}
```

**20. Check if a Binary Tree is a Sum Tree:**
```kotlin
fun isSumTree(root: TreeNode?): Boolean {
    if (root == null || (root.left == null && root.right == null)) return true

    val leftSum = sum(root.left)
    val rightSum = sum(root.right)

    return root.value == leftSum + rightSum && isSumTree(root.left) && isSumTree(root.right)
}

fun sum(node: TreeNode?): Int {
    if (node == null) return 0
    return sum(node.left) + node.value + sum(node.right)
}

```

**21. Print Nodes at K distance from the Root:**
```kotlin
fun printKDistanceNodes(root: TreeNode?, k: Int) {
    if (root == null || k < 0) return
    if (k == 0) {
        println(root.value)
        return
    }
    printKDistanceNodes(root.left, k - 1)
    printKDistanceNodes(root.right, k - 1)
}

```

**22. Print Nodes at K distance from the Given Node:**
```kotlin
fun printKDistanceFromNode(root: TreeNode?, target: TreeNode?, k: Int): Int {
    if (root == null || target == null || k < 0) return -1
    if (root == target) {
        printKDistanceNodes(target, k)
        return 0
    }
    val dl = printKDistanceFromNode(root.left, target, k)
    if (dl != -1) {
        if (dl + 1 == k) println(root.value)
        else printKDistanceNodes(root.right, k - dl - 2)
        return dl + 1
    }
    val dr = printKDistanceFromNode(root.right, target, k)
    if (dr != -1) {
        if (dr + 1 == k) println(root.value)
        else printKDistanceNodes(root.left, k - dr - 2)
        return dr + 1
    }
    return -1
}

```

**23. Convert Binary Tree to Doubly Linked List (In-order):**
```kotlin
class DoublyListNode(var value: Int) {
    var prev: DoublyListNode? = null
    var next: DoublyListNode? = null
}

fun treeToDoublyList(root: TreeNode?): DoublyListNode? {
    if (root == null) return null
    val dummy = DoublyListNode(-1)
    var prev: DoublyListNode? = dummy
    var current: TreeNode? = root
    val stack = Stack<TreeNode>()

    while (current != null || stack.isNotEmpty()) {
        while (current != null) {
            stack.push(current)
            current = current.left
        }
        current = stack.pop()
        val newNode = DoublyListNode(current.value)
        prev?.next = newNode
        newNode.prev = prev
        prev = newNode
        current = current.right
    }
    dummy.next?.prev = null
    return dummy.next
}

```

**24. Convert Binary Tree to Doubly Linked List (Pre-order):**
```kotlin
fun treeToDoublyListPreOrder(root: TreeNode?): DoublyListNode? {
    if (root == null) return null
    val dummy = DoublyListNode(-1)
    var prev: DoublyListNode? = dummy
    val stack = Stack<TreeNode>()
    stack.push(root)

    while (stack.isNotEmpty()) {
        val current = stack.pop()
        val newNode = DoublyListNode(current.value)
        prev?.next = newNode
        newNode.prev = prev
        prev = newNode

        if (current.right != null) stack.push(current.right)
        if (current.left != null) stack.push(current.left)
    }
    dummy.next?.prev = null
    return dummy.next
}
```

**25. Convert Binary Tree to Doubly Linked List (Post-order):**
```kotlin
fun treeToDoublyListPostOrder(root: TreeNode?): DoublyListNode? {
    if (root == null) return null
    val dummy = DoublyListNode(-1)
    var prev: DoublyListNode? = dummy
    val stack1 = Stack<TreeNode>()
    val stack2 = Stack<TreeNode>()

    stack1.push(root)
    while (stack1.isNotEmpty()) {
        val current = stack1.pop()
        stack2.push(current)

        if (current.left != null) stack1.push(current.left)
        if (current.right != null) stack1.push(current.right)
    }

    while (stack2.isNotEmpty()) {
        val current = stack2.pop()
        val newNode = DoublyListNode(current.value)
        prev?.next = newNode
        newNode.prev = prev
        prev = newNode
    }

    dummy.next?.prev = null
    return dummy.next
}
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```
```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```

```kotlin
```


