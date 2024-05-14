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
    return false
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

**26. Serialize and Deserialize a Binary Tree:**
```kotlin
fun serialize(root: TreeNode?): String {
    val sb = StringBuilder()
    serializeHelper(root, sb)
    return sb.toString()
}

fun serializeHelper(root: TreeNode?, sb: StringBuilder) {
    if (root == null) {
        sb.append("null,")
        return
    }
    sb.append(root.value).append(",")
    serializeHelper(root.left, sb)
    serializeHelper(root.right, sb)
}

fun deserialize(data: String): TreeNode? {
    val queue = LinkedList<String>()
    queue.addAll(data.split(","))

    return deserializeHelper(queue)
}

fun deserializeHelper(queue: Queue<String>): TreeNode? {
    val value = queue.poll()
    if (value == "null") return null
    val node = TreeNode(value.toInt())
    node.left = deserializeHelper(queue)
    node.right = deserializeHelper(queue)
    return node
}

```

**27. Check if a Binary Tree is a Binary Search Tree:**
```kotlin
fun isValidBST(root: TreeNode?): Boolean {
    return isValidBSTHelper(root, Int.MIN_VALUE, Int.MAX_VALUE)
}

fun isValidBSTHelper(root: TreeNode?, min: Int, max: Int): Boolean {
    if (root == null) return true
    if (root.value <= min || root.value >= max) return false
    return isValidBSTHelper(root.left, min, root.value) && isValidBSTHelper(root.right, root.value, max)
}
```

**28. Print All Paths from Root to Leaf Nodes:**
```kotlin
fun printAllPaths(root: TreeNode?) {
    printAllPathsHelper(root, ArrayList())
}

fun printAllPathsHelper(root: TreeNode?, path: ArrayList<Int>) {
    if (root == null) return
    path.add(root.value)
    if (root.left == null && root.right == null) {
        println(path.joinToString(" -> "))
    } else {
        printAllPathsHelper(root.left, ArrayList(path))
        printAllPathsHelper(root.right, ArrayList(path))
    }
}

```

**29. Print Ancestors of a Given Node in Binary Tree:**
```kotlin
fun printAncestors(root: TreeNode?, node: TreeNode): Boolean {
    if (root == null) return false
    if (root.left == node || root.right == node || printAncestors(root.left, node) || printAncestors(root.right, node)) {
        print("${root.value} ")
        return true
    }
    return false
}

```

**30. Lowest Common Ancestor (LCA) of Two Nodes:**
```kotlin
fun lowestCommonAncestor(root: TreeNode?, p: TreeNode?, q: TreeNode?): TreeNode? {
    if (root == null || root == p || root == q) return root

    val left = lowestCommonAncestor(root.left, p, q)
    val right = lowestCommonAncestor(root.right, p, q)

    return if (left != null && right != null) root
    else left ?: right
}
```

**31. Check if a Binary Tree has a Path Sum:**
```kotlin
fun hasPathSum(root: TreeNode?, sum: Int): Boolean {
    if (root == null) return false
    if (root.left == null && root.right == null && root.value == sum) return true
    return hasPathSum(root.left, sum - root.value) || hasPathSum(root.right, sum - root.value)
}
```

**32. Delete a Node in a Binary Search Tree:**
```kotlin
fun deleteNode(root: TreeNode?, key: Int): TreeNode? {
    if (root == null) return null
    if (key < root.value) {
        root.left = deleteNode(root.left, key)
    } else if (key > root.value) {
        root.right = deleteNode(root.right, key)
    } else {
        if (root.left == null) return root.right
        if (root.right == null) return root.left
        val successor = findSuccessor(root.right!!)
        root.value = successor.value
        root.right = deleteNode(root.right, successor.value)
    }
    return root
}

fun findSuccessor(root: TreeNode): TreeNode {
    var current = root
    while (current.left != null) {
        current = current.left!!
    }
    return current
}
```

**33. Convert Sorted Array to Binary Search Tree (BST):**
```kotlin
fun sortedArrayToBST(nums: IntArray): TreeNode? {
    return sortedArrayToBST(nums, 0, nums.size - 1)
}

fun sortedArrayToBST(nums: IntArray, left: Int, right: Int): TreeNode? {
    if (left > right) return null
    val mid = left + (right - left) / 2
    val root = TreeNode(nums[mid])
    root.left = sortedArrayToBST(nums, left, mid - 1)
    root.right = sortedArrayToBST(nums, mid + 1, right)
    return root
}
```

**34. Convert Sorted Linked List to Binary Search Tree (BST):**
```kotlin
class ListNode(var `val`: Int) {
    var next: ListNode? = null
}

fun sortedListToBST(head: ListNode?): TreeNode? {
    if (head == null) return null
    return sortedListToBST(head, null)
}

fun sortedListToBST(start: ListNode?, end: ListNode?): TreeNode? {
    if (start == end) return null
    val mid = findMiddle(start, end)
    val root = TreeNode(mid!!.`val`)
    root.left = sortedListToBST(start, mid)
    root.right = sortedListToBST(mid.next, end)
    return root
}

fun findMiddle(start: ListNode?, end: ListNode?): ListNode? {
    var slow = start
    var fast = start
    while (fast != end && fast?.next != end) {
        slow = slow?.next
        fast = fast?.next?.next
    }
    return slow
}
```

**35. Count Complete Tree Nodes:**
```kotlin
fun countNodes(root: TreeNode?): Int {
    if (root == null) return 0

    val leftHeight = getLeftHeight(root)
    val rightHeight = getRightHeight(root)

    return if (leftHeight == rightHeight) {
        (1 shl leftHeight) - 1
    } else {
        1 + countNodes(root.left) + countNodes(root.right)
    }
}

fun getLeftHeight(root: TreeNode?): Int {
    var height = 0
    var current = root
    while (current != null) {
        height++
        current = current.left
    }
    return height
}

fun getRightHeight(root: TreeNode?): Int {
    var height = 0
    var current = root
    while (current != null) {
        height++
        current = current.right
    }
    return height
}
```

**36. Sum of Left Leaves in a Binary Tree:**
```kotlin
fun sumOfLeftLeaves(root: TreeNode?): Int {
    if (root == null) return 0
    var sum = 0
    if (root.left != null && root.left?.left == null && root.left?.right == null) {
        sum += root.left!!.value
    }
    sum += sumOfLeftLeaves(root.left)
    sum += sumOfLeftLeaves(root.right)
    return sum
}
```
**37. Flatten Binary Tree to Linked List:**
```kotlin
fun flatten(root: TreeNode?) {
    if (root == null) return
    val stack = Stack<TreeNode>()
    stack.push(root)

    while (stack.isNotEmpty()) {
        val current = stack.pop()
        if (current.right != null) stack.push(current.right)
        if (current.left != null) stack.push(current.left)

        if (stack.isNotEmpty()) {
            current.right = stack.peek()
        }
        current.left = null
    }
}
```

**38. Construct Binary Tree from Preorder and Inorder Traversal:**
```kotlin
fun buildTree(preorder: IntArray, inorder: IntArray): TreeNode? {
    val map = HashMap<Int, Int>()
    inorder.forEachIndexed { index, value -> map[value] = index }
    return buildTree(preorder, 0, preorder.size - 1, inorder, 0, inorder.size - 1, map)
}

fun buildTree(preorder: IntArray, preStart: Int, preEnd: Int, inorder: IntArray, inStart: Int, inEnd: Int, map: HashMap<Int, Int>): TreeNode? {
    if (preStart > preEnd || inStart > inEnd) return null
    val rootValue = preorder[preStart]
    val root = TreeNode(rootValue)
    val rootIndex = map[rootValue] ?: 0
    val leftNodes = rootIndex - inStart
    root.left = buildTree(preorder, preStart + 1, preStart + leftNodes, inorder, inStart, rootIndex - 1, map)
    root.right = buildTree(preorder, preStart + leftNodes + 1, preEnd, inorder, rootIndex + 1, inEnd, map)
    return root
}
```

**39. Construct Binary Tree from Inorder and Postorder Traversal:**
```kotlin
fun buildTree(inorder: IntArray, postorder: IntArray): TreeNode? {
    val map = HashMap<Int, Int>()
    inorder.forEachIndexed { index, value -> map[value] = index }
    return buildTree(inorder, 0, inorder.size - 1, postorder, 0, postorder.size - 1, map)
}

fun buildTree(inorder: IntArray, inStart: Int, inEnd: Int, postorder: IntArray, postStart: Int, postEnd: Int, map: HashMap<Int, Int>): TreeNode? {
    if (inStart > inEnd || postStart > postEnd) return null
    val rootValue = postorder[postEnd]
    val root = TreeNode(rootValue)
    val rootIndex = map[rootValue] ?: 0
    val leftNodes = rootIndex - inStart
    root.left = buildTree(inorder, inStart, rootIndex - 1, postorder, postStart, postStart + leftNodes - 1, map)
    root.right = buildTree(inorder, rootIndex + 1, inEnd, postorder, postStart + leftNodes, postEnd - 1, map)
    return root
}
```

**40. Count Univalue Subtrees:**
```kotlin
fun countUnivalSubtrees(root: TreeNode?): Int {
    val count = IntArray(1)
    countUnivalSubtreesHelper(root, count)
    return count[0]
}

fun countUnivalSubtreesHelper(root: TreeNode?, count: IntArray): Boolean {
    if (root == null) return true
    val left = countUnivalSubtreesHelper(root.left, count)
    val right = countUnivalSubtreesHelper(root.right, count)

    if (left && right) {
        if (root.left != null && root.value != root.left!!.value) return false
        if (root.right != null && root.value != root.right!!.value) return false
        count[0]++
        return true
    }
    return false
}
```

**41. Diameter of Binary Tree:**
```kotlin
fun diameterOfBinaryTree(root: TreeNode?): Int {
    val result = intArrayOf(0)
    diameterOfBinaryTreeHelper(root, result)
    return result[0]
}

fun diameterOfBinaryTreeHelper(root: TreeNode?, result: IntArray): Int {
    if (root == null) return 0
    val left = diameterOfBinaryTreeHelper(root.left, result)
    val right = diameterOfBinaryTreeHelper(root.right, result)
    result[0] = maxOf(result[0], left + right)
    return 1 + maxOf(left, right)
}
```

**42. Check if Binary Tree is Symmetric (Mirror):**
```kotlin
fun isSymmetric(root: TreeNode?): Boolean {
    return isMirror(root, root)
}

fun isMirror(t1: TreeNode?, t2: TreeNode?): Boolean {
    if (t1 == null && t2 == null) return true
    if (t1 == null || t2 == null) return false
    return t1.value == t2.value && isMirror(t1.left, t2.right) && isMirror(t1.right, t2.left)
}
```

**43. Vertical Order Traversal of a Binary Tree:**
```kotlin
fun verticalOrder(root: TreeNode?): List<List<Int>> {
    if (root == null) return emptyList()
    val map = TreeMap<Int, ArrayList<Int>>()
    val queue = LinkedList<Pair<TreeNode, Int>>()
    queue.offer(Pair(root, 0))

    while (queue.isNotEmpty()) {
        val (node, col) = queue.poll()
        map.computeIfAbsent(col) { ArrayList() }.add(node.value)
        if (node.left != null) queue.offer(Pair(node.left!!, col - 1))
        if (node.right != null) queue.offer(Pair(node.right!!, col + 1))
    }

    return map.values.toList()
}
```

**44. Check if Two Binary Trees have the Same Leaves:**
```kotlin
fun leafSimilar(root1: TreeNode?, root2: TreeNode?): Boolean {
    val leaves1 = ArrayList<Int>()
    val leaves2 = ArrayList<Int>()
    getLeaves(root1, leaves1)
    getLeaves(root2, leaves2)
    return leaves1 == leaves2
}

fun getLeaves(root: TreeNode?, leaves: ArrayList<Int>) {
    if (root == null) return
    if (root.left == null && root.right == null) {
        leaves.add(root.value)
    }
    getLeaves(root.left, leaves)
    getLeaves(root.right, leaves)
}
```

**45. Find the Nearest Right Node in the Binary Tree:**
```kotlin
fun findNearestRightNode(root: TreeNode?, u: TreeNode?): TreeNode? {
    if (root == null || u == null) return null
    val queue = LinkedList<TreeNode>()
    queue.offer(root)

    while (queue.isNotEmpty()) {
        val size = queue.size
        var found = false
        for (i in 0 until size) {
            val node = queue.poll()
            if (found) return node
            if (node == u) found = true
            if (node.left != null) queue.offer(node.left!!)
            if (node.right != null) queue.offer(node.right!!)
        }
    }
    return null
}
```

**46. Populating Next Right Pointers in Each Node:**
```kotlin
class Node(var `val`: Int) {
    var left: Node? = null
    var right: Node? = null
    var next: Node? = null
}

fun connect(root: Node?): Node? {
    if (root == null) return null
    val queue = LinkedList<Node>()
    queue.offer(root)

    while (queue.isNotEmpty()) {
        val size = queue.size
        var prev: Node? = null
        for (i in 0 until size) {
            val node = queue.poll()
            if (prev != null) prev.next = node
            prev = node
            if (node.left != null) queue.offer(node.left!!)
            if (node.right != null) queue.offer(node.right!!)
        }
    }
    return root
}
```

**47.Binary Tree Right Side View:**
```kotlin
fun rightSideView(root: TreeNode?): List<Int> {
    val result = mutableListOf<Int>()
    if (root == null) return result
    val queue = LinkedList<TreeNode>()
    queue.offer(root)

    while (queue.isNotEmpty()) {
        val size = queue.size
        for (i in 0 until size) {
            val node = queue.poll()
            if (i == size - 1) result.add(node.value)
            if (node.left != null) queue.offer(node.left!!)
            if (node.right != null) queue.offer(node.right!!)
        }
    }
    return result
}
```

**48. Binary Tree Zigzag Level Order Traversal:**
```kotlin
fun zigzagLevelOrder(root: TreeNode?): List<List<Int>> {
    val result = mutableListOf<List<Int>>()
    if (root == null) return result
    val queue = LinkedList<TreeNode>()
    queue.offer(root)
    var zigzag = false

    while (queue.isNotEmpty()) {
        val level = mutableListOf<Int>()
        val size = queue.size
        for (i in 0 until size) {
            val node = queue.poll()
            if (zigzag) {
                level.add(0, node.value)
            } else {
                level.add(node.value)
            }
            if (node.left != null) queue.offer(node.left!!)
            if (node.right != null) queue.offer(node.right!!)
        }
        result.add(level)
        zigzag = !zigzag
    }
    return result
}
```

**49. Path Sum II:**
```kotlin
fun pathSum(root: TreeNode?, sum: Int): List<List<Int>> {
    val result = mutableListOf<List<Int>>()
    pathSumHelper(root, sum, mutableListOf(), result)
    return result
}

fun pathSumHelper(root: TreeNode?, sum: Int, path: MutableList<Int>, result: MutableList<List<Int>>) {
    if (root == null) return
    path.add(root.value)
    if (root.left == null && root.right == null && root.value == sum) {
        result.add(ArrayList(path))
    } else {
        pathSumHelper(root.left, sum - root.value, path, result)
        pathSumHelper(root.right, sum - root.value, path, result)
    }
    path.removeAt(path.size - 1)
}

```

**50. All Possible Full Binary Trees:**
```kotlin
fun allPossibleFBT(N: Int): List<TreeNode?> {
    if (N % 2 == 0) return emptyList()
    if (N == 1) return listOf(TreeNode(0))
    val result = mutableListOf<TreeNode?>()
    for (i in 1 until N step 2) {
        val leftTrees = allPossibleFBT(i)
        val rightTrees = allPossibleFBT(N - i - 1)
        for (left in leftTrees) {
            for (right in rightTrees) {
                val root = TreeNode(0)
                root.left = left
                root.right = right
                result.add(root)
            }
        }
    }
    return result
}

```

**51. Binary Tree Pruning:**
```kotlin
fun pruneTree(root: TreeNode?): TreeNode? {
    if (root == null) return null
    root.left = pruneTree(root.left)
    root.right = pruneTree(root.right)
    return if (root.value == 0 && root.left == null && root.right == null) null else root
}
```

**52. Find Bottom Left Tree Value:**
```kotlin
fun findBottomLeftValue(root: TreeNode?): Int {
    val queue = LinkedList<TreeNode>()
    queue.offer(root)
    var result = 0

    while (queue.isNotEmpty()) {
        val size = queue.size
        for (i in 0 until size) {
            val node = queue.poll()
            if (i == 0) result = node.value
            if (node.left != null) queue.offer(node.left!!)
            if (node.right != null) queue.offer(node.right!!)
        }
    }
    return result
}
```

**53. Longest Univalue Path:**
```kotlin
var longestPath = 0

fun longestUnivaluePath(root: TreeNode?): Int {
    longestPath = 0
    longestUnivaluePathHelper(root)
    return longestPath
}

fun longestUnivaluePathHelper(root: TreeNode?): Int {
    if (root == null) return 0
    val left = longestUnivaluePathHelper(root.left)
    val right = longestUnivaluePathHelper(root.right)
    var leftPath = 0
    var rightPath = 0
    if (root.left != null && root.left!!.value == root.value) {
        leftPath = left + 1
    }
    if (root.right != null && root.right!!.value == root.value) {
        rightPath = right + 1
    }
    longestPath = maxOf(longestPath, leftPath + rightPath)
    return maxOf(leftPath, rightPath)
}
```

**54. Find Duplicate Subtrees:**
```kotlin
fun findDuplicateSubtrees(root: TreeNode?): List<TreeNode?> {
    val result = mutableListOf<TreeNode?>()
    val map = HashMap<String, Int>()
    collect(root, map, result)
    return result
}

fun collect(root: TreeNode?, map: HashMap<String, Int>, result: MutableList<TreeNode?>): String {
    if (root == null) return "#"
    val serial = root.value.toString() + "," + collect(root.left, map, result) + "," + collect(root.right, map, result)
    val count = map.getOrDefault(serial, 0)
    if (count == 1) result.add(root)
    map[serial] = count + 1
    return serial
}
```

**55. Find Leaves of Binary Tree:**
```kotlin
fun findLeaves(node: TreeNode?): List<List<Int>> {
    val result = mutableListOf<List<Int>>()
    var root = node
    while (root != null) {
        val leaves = mutableListOf<Int>()
        root = removeLeaves(root, leaves)
        result.add(leaves)
    }
    return result
}

fun removeLeaves(root: TreeNode?, leaves: MutableList<Int>): TreeNode? {
    if (root == null) return null
    if (root.left == null && root.right == null) {
        leaves.add(root.`val`)
        return null
    }
    root.left = removeLeaves(root.left, leaves)
    root.right = removeLeaves(root.right, leaves)
    return root
}
```

**56. Delete Nodes And Return Forest:**
```kotlin
fun delNodes(root: TreeNode?, to_delete: IntArray): List<TreeNode?> {
    val result = mutableListOf<TreeNode?>()
    val set = HashSet<Int>()
    to_delete.forEach { set.add(it) }
    delNodesHelper(root, set, result, true)
    return result
}

fun delNodesHelper(root: TreeNode?, set: HashSet<Int>, result: MutableList<TreeNode?>, isNewRoot: Boolean): TreeNode? {
    if (root == null) return null
    val deleted = set.contains(root.value)
    if (isNewRoot && !deleted) result.add(root)
    root.left = delNodesHelper(root.left, set, result, deleted)
    root.right = delNodesHelper(root.right, set, result, deleted)
    return if (deleted) null else root
}
```

**57. Maximum Width of Binary Tree:**
```kotlin
fun widthOfBinaryTree(root: TreeNode?): Int {
    if (root == null) return 0
    var maxWidth = 0
    val queue = LinkedList<Pair<TreeNode, Int>>()
    queue.offer(Pair(root, 1))

    while (queue.isNotEmpty()) {
        val size = queue.size
        var left = 0
        var right = 0
        for (i in 0 until size) {
            val (node, pos) = queue.poll()
            if (i == 0) left = pos
            if (i == size - 1) right = pos
            if (node.left != null) queue.offer(Pair(node.left!!, 2 * pos))
            if (node.right != null) queue.offer(Pair(node.right!!, 2 * pos + 1))
        }
        maxWidth = maxOf(maxWidth, right - left + 1)
    }
    return maxWidth
}
```

**58. Maximum Depth of N-ary Tree:**
```kotlin
class Node(var `val`: Int) {
    var children: List<Node?> = listOf()
}

fun maxDepth(root: Node?): Int {
    if (root == null) return 0
    var depth = 0
    for (child in root.children) {
        depth = maxOf(depth, maxDepth(child))
    }
    return depth + 1
}
```

**59. Minimum Depth of Binary Tree:**
```kotlin
fun minDepth(root: TreeNode?): Int {
    if (root == null) return 0
    val left = minDepth(root.left)
    val right = minDepth(root.right)
    return if (left == 0 || right == 0) left + right + 1 else minOf(left, right) + 1
}
```

**60. Count Nodes in Complete Binary Tree:**
```kotlin
fun countNodes(root: TreeNode?): Int {
    if (root == null) return 0
    var leftHeight = 0
    var rightHeight = 0
    var left = root
    var right = root

    while (left != null) {
        leftHeight++
        left = left.left
    }

    while (right != null) {
        rightHeight++
        right = right.right
    }

    if (leftHeight == rightHeight) return (1 shl leftHeight) - 1
    return 1 + countNodes(root.left) + countNodes(root.right)
}
```

**61. Connect All Level Order Siblings:**
```kotlin
class TreeNode(var value: Int) {
    var left: TreeNode? = null
    var right: TreeNode? = null
    var next: TreeNode? = null
}

fun connectAllLevelOrderSiblings(root: TreeNode?) {
    if (root == null) return
    val queue = LinkedList<TreeNode>()
    queue.offer(root)

    while (queue.isNotEmpty()) {
        val size = queue.size
        var previous: TreeNode? = null
        for (i in 0 until size) {
            val current = queue.poll()
            if (previous != null) previous.next = current
            previous = current
            if (current.left != null) queue.offer(current.left!!)
            if (current.right != null) queue.offer(current.right!!)
        }
    }
}
```

**62. Connect All Level Order Siblings II:**
```kotlin
class TreeNode(var value: Int) {
    var left: TreeNode? = null
    var right: TreeNode? = null
    var next: TreeNode? = null
}

fun connectAllLevelOrderSiblingsII(root: TreeNode?) {
    if (root == null) return
    var current: TreeNode? = root
    while (current != null) {
        var head: TreeNode? = TreeNode(-1)
        var tail: TreeNode? = head
        var temp: TreeNode? = current

        while (temp != null) {
            if (temp.left != null) {
                tail?.next = temp.left
                tail = tail?.next
            }
            if (temp.right != null) {
                tail?.next = temp.right
                tail = tail?.next
            }
            temp = temp.next
        }
        current = head?.next
    }
}
```

**63. Find the Closest Leaf in a Binary Tree:**
```kotlin
class TreeNode(var value: Int) {
    var left: TreeNode? = null
    var right: TreeNode? = null
}

class GraphNode(var value: Int) {
    var neighbors: MutableList<GraphNode> = mutableListOf()
}

fun findClosestLeaf(root: TreeNode?, k: Int): Int {
    val graph = mutableMapOf<TreeNode, MutableList<TreeNode>>()
    val queue = LinkedList<TreeNode>()
    val visited = mutableSetOf<TreeNode>()

    buildGraph(root, null, graph)
    val startNode = findStartNode(root, k, queue, visited)

    while (queue.isNotEmpty()) {
        val node = queue.poll()
        if (node != null) {
            if (node.left == null && node.right == null) return node.value
            visited.add(node)
            graph[node]?.forEach { neighbor ->
                if (!visited.contains(neighbor)) {
                    queue.offer(neighbor)
                }
            }
        }
    }
    return -1
}

fun buildGraph(node: TreeNode?, parent: TreeNode?, graph: MutableMap<TreeNode, MutableList<TreeNode>>) {
    if (node == null) return
    if (parent != null) {
        graph.computeIfAbsent(node) { mutableListOf() }.add(parent)
        graph.computeIfAbsent(parent) { mutableListOf() }.add(node)
    }
    buildGraph(node.left, node, graph)
    buildGraph(node.right, node, graph)
}

fun findStartNode(node: TreeNode?, k: Int, queue: LinkedList<TreeNode>, visited: MutableSet<TreeNode>): TreeNode? {
    if (node == null) return null
    if (node.value == k) {
        queue.offer(node)
        visited.add(node)
        return node
    }
    val left = findStartNode(node.left, k, queue, visited)
    if (left != null) return node
    val right = findStartNode(node.right, k, queue, visited)
    if (right != null) return node
    return null
}
```

**64. Second Minimum Node In a Binary Tree:**
```kotlin
fun findSecondMinimumValue(root: TreeNode?): Int {
    if (root == null || root.left == null) return -1
    val left = if (root.left!!.value == root.value) findSecondMinimumValue(root.left) else root.left!!.value
    val right = if (root.right!!.value == root.value) findSecondMinimumValue(root.right) else root.right!!.value

    return if (left == -1 || right == -1) maxOf(left, right) else minOf(left, right)
}
```

**65. Count Complete Tree Nodes:**
```kotlin
fun countNodes(root: TreeNode?): Int {
    if (root == null) return 0
    val leftHeight = getHeight(root.left)
    val rightHeight = getHeight(root.right)

    return if (leftHeight == rightHeight) {
        (1 shl leftHeight) + countNodes(root.right)
    } else {
        (1 shl rightHeight) + countNodes(root.left)
    }
}

fun getHeight(node: TreeNode?): Int {
    var height = 0
    var current = node
    while (current != null) {
        height++
        current = current.left
    }
    return height
}
```

**66. Delete Node in a BST:**
```kotlin
fun deleteNode(root: TreeNode?, key: Int): TreeNode? {
    if (root == null) return null
    if (key < root.value) {
        root.left = deleteNode(root.left, key)
    } else if (key > root.value) {
        root.right = deleteNode(root.right, key)
    } else {
        if (root.left == null) return root.right
        if (root.right == null) return root.left
        val successor = findSuccessor(root.right!!)
        root.value = successor.value
        root.right = deleteNode(root.right, successor.value)
    }
    return root
}

fun findSuccessor(root: TreeNode): TreeNode {
    var current = root
    while (current.left != null) {
        current = current.left!!
    }
    return current
}
```

**67. Kth Smallest Element in a BST:**
```kotlin
fun kthSmallest(root: TreeNode?, k: Int): Int {
    val stack = Stack<TreeNode>()
    var current = root
    var count = 0
    var result = 0

    while (current != null || stack.isNotEmpty()) {
        while (current != null) {
            stack.push(current)
            current = current.left
        }
        current = stack.pop()
        count++
        if (count == k) {
            result = current.value
            break
        }
        current = current.right
    }
    return result
}
```

**68. Maximum Depth of Binary Tree:**
```kotlin
fun maxDepth(root: TreeNode?): Int {
    if (root == null) return 0
    val leftDepth = maxDepth(root.left)
    val rightDepth = maxDepth(root.right)
    return maxOf(leftDepth, rightDepth) + 1
}
```

**69. Sum Root to Leaf Numbers:**
```kotlin
fun sumNumbers(root: TreeNode?): Int {
    return sumNumbers(root, 0)
}

fun sumNumbers(root: TreeNode?, current: Int): Int {
    if (root == null) return 0
    val newSum = current * 10 + root.value
    if (root.left == null && root.right == null) return newSum
    return sumNumbers(root.left, newSum) + sumNumbers(root.right, newSum)
}
```

**70. Sum of Root To Leaf Binary Numbers:**
```kotlin
fun sumRootToLeaf(root: TreeNode?): Int {
    return sumRootToLeaf(root, 0)
}

fun sumRootToLeaf(root: TreeNode?, current: Int): Int {
    if (root == null) return 0
    val newSum = (current shl 1) or root.value
    if (root.left == null && root.right == null) return newSum
    return sumRootToLeaf(root.left, newSum) + sumRootToLeaf(root.right, newSum)
}
```

**71. Sum of Left Leaves:**
```kotlin
fun sumOfLeftLeaves(root: TreeNode?): Int {
    if (root == null) return 0
    var sum = 0
    if (root.left != null && root.left?.left == null && root.left?.right == null) {
        sum += root.left!!.value
    }
    sum += sumOfLeftLeaves(root.left)
    sum += sumOfLeftLeaves(root.right)
    return sum
}
```

**72. Maximum Binary Tree:**
```kotlin
fun constructMaximumBinaryTree(nums: IntArray): TreeNode? {
    return constructMaximumBinaryTree(nums, 0, nums.size - 1)
}

fun constructMaximumBinaryTree(nums: IntArray, start: Int, end: Int): TreeNode? {
    if (start > end) return null
    var maxIndex = start
    for (i in start..end) {
        if (nums[i] > nums[maxIndex]) {
            maxIndex = i
        }
    }
    val root = TreeNode(nums[maxIndex])
    root.left = constructMaximumBinaryTree(nums, start, maxIndex - 1)
    root.right = constructMaximumBinaryTree(nums, maxIndex + 1, end)
    return root
}
```

**73. Binary Tree Level Order Traversal II:**
```kotlin
fun levelOrderBottom(root: TreeNode?): List<List<Int>> {
    val result = mutableListOf<List<Int>>()
    if (root == null) return result
    val queue = LinkedList<TreeNode>()
    queue.offer(root)

    while (queue.isNotEmpty()) {
        val level = mutableListOf<Int>()
        val size = queue.size
        for (i in 0 until size) {
            val node = queue.poll()
            level.add(node.value)
            if (node.left != null) queue.offer(node.left!!)
            if (node.right != null) queue.offer(node.right!!)
        }
        result.add(0, level)
    }
    return result
}
```

**74. Same Tree:**
```kotlin
fun isSameTree(p: TreeNode?, q: TreeNode?): Boolean {
    if (p == null && q == null) return true
    if (p == null || q == null) return false
    return p.value == q.value && isSameTree(p.left, q.left) && isSameTree(p.right, q.right)
}
```

**75. Minimum Absolute Difference in BST:**
```kotlin
fun getMinimumDifference(root: TreeNode?): Int {
    val list = mutableListOf<Int>()
    inorderTraversal(root, list)
    var minDiff = Int.MAX_VALUE
    for (i in 1 until list.size) {
        minDiff = minOf(minDiff, list[i] - list[i - 1])
    }
    return minDiff
}

fun inorderTraversal(root: TreeNode?, list: MutableList<Int>) {
    if (root == null) return
    inorderTraversal(root.left, list)
    list.add(root.value)
    inorderTraversal(root.right, list)
}
```

**76. Lowest Common Ancestor of a Binary Search Tree:**
```kotlin
fun lowestCommonAncestor(root: TreeNode?, p: TreeNode?, q: TreeNode?): TreeNode? {
    if (root == null || p == null || q == null) return null
    return if (root.value > p.value && root.value > q.value) {
        lowestCommonAncestor(root.left, p, q)
    } else if (root.value < p.value && root.value < q.value) {
        lowestCommonAncestor(root.right, p, q)
    } else {
        root
    }
}
```

**77. Binary Tree Preorder Traversal:**
```kotlin
fun preorderTraversal(root: TreeNode?): List<Int> {
    val result = mutableListOf<Int>()
    preorderTraversalHelper(root, result)
    return result
}

fun preorderTraversalHelper(root: TreeNode?, result: MutableList<Int>) {
    if (root == null) return
    result.add(root.value)
    preorderTraversalHelper(root.left, result)
    preorderTraversalHelper(root.right, result)
}
```

**78. Binary Tree Postorder Traversal:**
```kotlin
fun postorderTraversal(root: TreeNode?): List<Int> {
    val result = mutableListOf<Int>()
    postorderTraversalHelper(root, result)
    return result
}

fun postorderTraversalHelper(root: TreeNode?, result: MutableList<Int>) {
    if (root == null) return
    postorderTraversalHelper(root.left, result)
    postorderTraversalHelper(root.right, result)
    result.add(root.value)
}
```

**79. Invert Binary Tree:**
```kotlin
fun invertTree(root: TreeNode?): TreeNode? {
    if (root == null) return null
    val left = invertTree(root.left)
    val right = invertTree(root.right)
    root.left = right
    root.right = left
    return root
}
```

**80. Convert Sorted Array to Binary Search Tree:**
```kotlin
fun sortedArrayToBST(nums: IntArray): TreeNode? {
    return sortedArrayToBST(nums, 0, nums.size - 1)
}

fun sortedArrayToBST(nums: IntArray, left: Int, right: Int): TreeNode? {
    if (left > right) return null
    val mid = left + (right - left) / 2
    val root = TreeNode(nums[mid])
    root.left = sortedArrayToBST(nums, left, mid - 1)
    root.right = sortedArrayToBST(nums, mid + 1, right)
    return root
}
```

**81. Convert Sorted List to Binary Search Tree:**
```kotlin
fun sortedListToBST(head: ListNode?): TreeNode? {
    val list = mutableListOf<Int>()
    var current = head
    while (current != null) {
        list.add(current.`val`)
        current = current.next
    }
    return sortedListToBST(list, 0, list.size - 1)
}

fun sortedListToBST(list: List<Int>, left: Int, right: Int): TreeNode? {
    if (left > right) return null
    val mid = left + (right - left) / 2
    val root = TreeNode(list[mid])
    root.left = sortedListToBST(list, left, mid - 1)
    root.right = sortedListToBST(list, mid + 1, right)
    return root
}
```

**82. Binary Tree Level Order Traversal:**
```kotlin
fun levelOrder(root: TreeNode?): List<List<Int>> {
    val result = mutableListOf<List<Int>>()
    if (root == null) return result
    val queue = LinkedList<TreeNode>()
    queue.offer(root)

    while (queue.isNotEmpty()) {
        val level = mutableListOf<Int>()
        val size = queue.size
        for (i in 0 until size) {
            val node = queue.poll()
            level.add(node.value)
            if (node.left != null) queue.offer(node.left!!)
            if (node.right != null) queue.offer(node.right!!)
        }
        result.add(level)
    }
    return result
}
```

**83. Binary Tree Maximum Path Sum:**
```kotlin
var maxSum = Int.MIN_VALUE

fun maxPathSum(root: TreeNode?): Int {
    maxSum = Int.MIN_VALUE
    maxPathSumHelper(root)
    return maxSum
}

fun maxPathSumHelper(root: TreeNode?): Int {
    if (root == null) return 0
    val left = maxPathSumHelper(root.left).coerceAtLeast(0)
    val right = maxPathSumHelper(root.right).coerceAtLeast(0)
    maxSum = maxOf(maxSum, left + right + root.value)
    return maxOf(left, right) + root.value
}
```

**84. Recover Binary Search Tree:**
```kotlin
fun recoverTree(root: TreeNode?) {
    val stack = Stack<TreeNode>()
    var current = root
    var prev: TreeNode? = null
    var first: TreeNode? = null
    var second: TreeNode? = null

    while (current != null || stack.isNotEmpty()) {
        while (current != null) {
            stack.push(current)
            current = current.left
        }
        current = stack.pop()
        if (prev != null && prev.value > current.value) {
            if (first == null) {
                first = prev
                second = current
            } else {
                second = current
            }
        }
        prev = current
        current = current.right
    }
    val temp = first!!.value
    first.value = second!!.value
    second.value = temp
}
```

**85. Find Largest Value in Each Tree Row:**
```kotlin
fun largestValues(root: TreeNode?): List<Int> {
    val result = mutableListOf<Int>()
    if (root == null) return result
    val queue = LinkedList<TreeNode>()
    queue.offer(root)

    while (queue.isNotEmpty()) {
        val size = queue.size
        var max = Int.MIN_VALUE
        for (i in 0 until size) {
            val node = queue.poll()
            max = maxOf(max, node.value)
            if (node.left != null) queue.offer(node.left!!)
            if (node.right != null) queue.offer(node.right!!)
        }
        result.add(max)
    }
    return result
}
```

**86. Binary Tree Paths:**
```kotlin
fun binaryTreePaths(root: TreeNode?): List<String> {
    val result = mutableListOf<String>()
    if (root == null) return result
    binaryTreePathsHelper(root, "", result)
    return result
}

fun binaryTreePathsHelper(root: TreeNode?, path: String, result: MutableList<String>) {
    if (root == null) return
    val newPath = if (path.isEmpty()) "${root.value}" else "$path->${root.value}"
    if (root.left == null && root.right == null) {
        result.add(newPath)
        return
    }
    binaryTreePathsHelper(root.left, newPath, result)
    binaryTreePathsHelper(root.right, newPath, result)
}
```

**87. Trim a Binary Search Tree:**
```kotlin
fun trimBST(root: TreeNode?, low: Int, high: Int): TreeNode? {
    if (root == null) return null
    if (root.value < low) return trimBST(root.right, low, high)
    if (root.value > high) return trimBST(root.left, low, high)
    root.left = trimBST(root.left, low, high)
    root.right = trimBST(root.right, low, high)
    return root
}
```

**88. Binary Tree Right Side View:**
```kotlin
fun rightSideView(root: TreeNode?): List<Int> {
    val result = mutableListOf<Int>()
    if (root == null) return result
    val queue = LinkedList<TreeNode>()
    queue.offer(root)

    while (queue.isNotEmpty()) {
        val size = queue.size
        for (i in 0 until size) {
            val node = queue.poll()
            if (i == size - 1) result.add(node.value)
            if (node.left != null) queue.offer(node.left!!)
            if (node.right != null) queue.offer(node.right!!)
        }
    }
    return result
}
```

**89. Lowest Common Ancestor of a Binary Tree:**
```kotlin
fun lowestCommonAncestor(root: TreeNode?, p: TreeNode?, q: TreeNode?): TreeNode? {
    if (root == null || root == p || root == q) return root
    val left = lowestCommonAncestor(root.left, p, q)
    val right = lowestCommonAncestor(root.right, p, q)
    if (left != null && right != null) return root
    return left ?: right
}
```

**90. Maximum Binary Tree II:**
```kotlin
fun insertIntoMaxTree(root: TreeNode?, `val`: Int): TreeNode? {
    if (root == null || root.value < `val`) {
        val newNode = TreeNode(`val`)
        newNode.left = root
        return newNode
    }
    root.right = insertIntoMaxTree(root.right, `val`)
    return root
}
```

**91. All Possible Full Binary Trees:**
```kotlin
fun allPossibleFBT(N: Int): List<TreeNode?> {
    if (N % 2 == 0) return emptyList()
    if (N == 1) return listOf(TreeNode(0))
    val result = mutableListOf<TreeNode?>()
    for (i in 1 until N step 2) {
        val leftTrees = allPossibleFBT(i)
        val rightTrees = allPossibleFBT(N - i - 1)
        for (left in leftTrees) {
            for (right in rightTrees) {
                val root = TreeNode(0)
                root.left = left
                root.right = right
                result.add(root)
            }
        }
    }
    return result
}
```

**92. Binary Tree Pruning:**
```kotlin
fun pruneTree(root: TreeNode?): TreeNode? {
    if (root == null) return null
    root.left = pruneTree(root.left)
    root.right = pruneTree(root.right)
    return if (root.value == 0 && root.left == null && root.right == null) null else root
}
```

**93. Find Bottom Left Tree Value:**
```kotlin
fun findBottomLeftValue(root: TreeNode?): Int {
    val queue = LinkedList<TreeNode>()
    queue.offer(root)
    var result = 0

    while (queue.isNotEmpty()) {
        val size = queue.size
        for (i in 0 until size) {
            val node = queue.poll()
            if (i == 0) result = node.value
            if (node.left != null) queue.offer(node.left!!)
            if (node.right != null) queue.offer(node.right!!)
        }
    }
    return result
}
```

**94. Longest Univalue Path:**
```kotlin
var longestPath = 0

fun longestUnivaluePath(root: TreeNode?): Int {
    longestPath = 0
    longestUnivaluePathHelper(root)
    return longestPath
}

fun longestUnivaluePathHelper(root: TreeNode?): Int {
    if (root == null) return 0
    val left = longestUnivaluePathHelper(root.left)
    val right = longestUnivaluePathHelper(root.right)
    var leftPath = 0
    var rightPath = 0
    if (root.left != null && root.left!!.value == root.value) {
        leftPath = left + 1
    }
    if (root.right != null && root.right!!.value == root.value) {
        rightPath = right + 1
    }
    longestPath = maxOf(longestPath, leftPath + rightPath)
    return maxOf(leftPath, rightPath)
}
```

**95. Find Duplicate Subtrees:**
```kotlin
fun findDuplicateSubtrees(root: TreeNode?): List<TreeNode?> {
    val result = mutableListOf<TreeNode?>()
    val map = HashMap<String, Int>()
    collect(root, map, result)
    return result
}

fun collect(root: TreeNode?, map: HashMap<String, Int>, result: MutableList<TreeNode?>): String {
    if (root == null) return "#"
    val serial = root.value.toString() + "," + collect(root.left, map, result) + "," + collect(root.right, map, result)
    val count = map.getOrDefault(serial, 0)
    if (count == 1) result.add(root)
    map[serial] = count + 1
    return serial
}
```

**96. Find Leaves of Binary Tree:**
```kotlin
fun findLeaves(root: TreeNode?): List<List<Int>> {
    val result = mutableListOf<List<Int>>()
    while (root != null) {
        val leaves = mutableListOf<Int>()
        root = removeLeaves(root, leaves)
        result.add(leaves)
    }
    return result
}
```

fun removeLeaves(root: TreeNode?, leaves: MutableList<Int>): TreeNode? {
    if (root == null) return null
    if (root.left == null && root.right == null) {
        leaves.add(root.value)
        return null
    }
    root.left = removeLeaves(root.left, leaves)
    root.right = removeLeaves(root.right, leaves)
    return root
}
```

**97. Delete Nodes And Return Forest:**
```kotlin
fun delNodes(root: TreeNode?, to_delete: IntArray): List<TreeNode?> {
    val result = mutableListOf<TreeNode?>()
    val set = HashSet<Int>()
    to_delete.forEach { set.add(it) }
    delNodesHelper(root, set, result, true)
    return result
}
```

fun delNodesHelper(root: TreeNode?, set: HashSet<Int>, result: MutableList<TreeNode?>, isNewRoot: Boolean): TreeNode? {
    if (root == null) return null
    val deleted = set.contains(root.value)
    if (isNewRoot && !deleted) result.add(root)
    root.left = delNodesHelper(root.left, set, result, deleted)
    root.right = delNodesHelper(root.right, set, result, deleted)
    return if (deleted) null else root
}
```

**98. Maximum Width of Binary Tree:**
```kotlin
fun widthOfBinaryTree(root: TreeNode?): Int {
    if (root == null) return 0
    var maxWidth = 0
    val queue = LinkedList<Pair<TreeNode, Int>>()
    queue.offer(Pair(root, 1))

    while (queue.isNotEmpty()) {
        val size = queue.size
        var left = 0
        var right = 0
        for (i in 0 until size) {
            val (node, pos) = queue.poll()
            if (i == 0) left = pos
            if (i == size - 1) right = pos
            if (node.left != null) queue.offer(Pair(node.left!!, 2 * pos))
            if (node.right != null) queue.offer(Pair(node.right!!, 2 * pos + 1))
        }
        maxWidth = maxOf(maxWidth, right - left + 1)
    }
    return maxWidth
}
```

**99. Maximum Depth of N-ary Tree:**
```kotlin
class Node(var `val`: Int) {
    var children: List<Node?> = listOf()
}

fun maxDepth(root: Node?): Int {
    if (root == null) return 0
    var depth = 0
    for (child in root.children) {
        depth = maxOf(depth, maxDepth(child))
    }
    return depth + 1
}
```

**100. Minimum Depth of Binary Tree:**
```kotlin
fun minDepth(root: TreeNode?): Int {
    if (root == null) return 0
    val left = minDepth(root.left)
    val right = minDepth(root.right)
    return if (left == 0 || right == 0) left + right + 1 else minOf(left, right) + 1
}
```

**101. Count Nodes in Complete Binary Tree:**
```kotlin
fun countNodes(root: TreeNode?): Int {
    if (root == null) return 0
    var leftHeight = 0
    var rightHeight = 0
    var left = root
    var right = root

    while (left != null) {
        leftHeight++
        left = left.left
    }

    while (right != null) {
        rightHeight++
        right = right.right
    }

    if (leftHeight == rightHeight) return (1 shl leftHeight) - 1
    return 1 + countNodes(root.left) + countNodes(root.right)
}
```