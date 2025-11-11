# -Code-Testcase-Testcase-Test-Result-2149.-Rearrange-Array-Elements-by-Sign
You are given a 0-indexed integer array nums of even length consisting of an equal number of positive and negative integers.

class Solution {
    public int[] rearrangeArray(int[] nums) 
    {
        int n= nums.length;
        int[]pos=new int [n/2];
        int[]neg=new int [n/2];
        int p=0,q=0;
        for(int num: nums)
        {
            if(num>0)
            {
                pos[p++]=num;
            }
            else
            {
                neg[q++]=num;
            }
        }
        int []result=new int[n];
        int i=0,j=0,k=0;
        while(i<n)
        {
            result[i++]=pos[j++];
            result[i++]=neg[k++];
        }
        return result;
        
    }
}
