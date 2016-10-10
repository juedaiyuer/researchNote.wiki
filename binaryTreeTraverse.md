#二叉数遍历#

##递归方法##

##非递归方法##

	/*
		* 1. 先序遍历，非递归方法
		* 2. 栈实现功能
		* 3. 右侧push
		* 4. TreeNode为二叉树的数据结构，head为二叉数的根节点
		* */
		public void preOrderUnRecur(TreeNode head){
		    System.out.println("非递归先序遍历二叉树");
		    if (head != null){
		        Stack<TreeNode> stack = new Stack<TreeNode>();
		        stack.add(head);
		        while (!stack.isEmpty()){
		            head = stack.pop();
		            System.out.println(head.value+",");

		            if (head.right != null){
		                stack.push(head.right);
		            }

		            if (head.left != null){
		                stack.push(head.left);
		            }

		        }
		    }
		}


	   /*
		* 1. 中序遍历，非递归；左中右
		* 2. 栈实现
		*
		* */
		public void inOrderUnRecur(TreeNode head){
		    System.out.println("中序遍历非递归二叉树方法");
		    if (head != null){
		        Stack<TreeNode> stack = new Stack<TreeNode>();
		        while (!stack.isEmpty() || head != null){
		            if (head != null){
		                stack.push(head);
		                head = head.left;
		            }else {
		                head = stack.pop();
		                System.out.print(head.value + ",");
		                head = head.right;
		            }
		        }
		    }
		}

	

