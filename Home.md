Welcome to the interview-prep wiki!

Create tree from array:
public static void insertNumbers(List<Integer> list) {
		
		Queue q = new Queue();
		TreeNode node = new TreeNode(list.get(0));
		int index = 1;
		q.offer(node);
		
		
		while (!q.isEmpty()) {
			
			TreeNode tempNode = (TreeNode)q.poll();
			
			if (index == list.length) {
				break;
			}
			
			tempNode.left = new TreeNode(list.get(++index));
			tempNode.right = new TreeNode(list.get(++index));
			
			q.offer(tempNode.left);
			q.offer(tempNode.right);
			
			
		}
	}
}