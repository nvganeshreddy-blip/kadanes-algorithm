# kadanes-algorithm
class Solution {
public:
    int maxSubArray(vector<int>& nums) {

        int max=INT_MIN;
        for(int i=0;i<nums.size();i++){
            int sum;
            sum += nums[i];
            if(max<sum)
            max=sum;
            if(sum<0) // if sum<0 there is nouse to carry it forward we acn make it 0 this is only optimisation required
            sum=0;
        }

        return max;
    }
};
