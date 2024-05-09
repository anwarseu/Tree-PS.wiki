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

26. Serialize and Deserialize a Binary Tree:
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

50. All Possible Full Binary Trees:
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

51. Binary Tree Pruning:
```kotlin
fun pruneTree(root: TreeNode?): TreeNode? {
    if (root == null) return null
    root.left = pruneTree(root.left)
    root.right = pruneTree(root.right)
    return if (root.value == 0 && root.left == null && root.right == null) null else root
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


