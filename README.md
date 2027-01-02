# C++
 
#include <vector>
#include <iostream>
using namespace std;
 
void findMax(const vector<int>& nums) {
	int maxVal = nums[0];
	for (size_t i = 1; i < nums.size(); ++i) { 
		if (nums[i] > maxVal) {
			maxVal = nums[i];
		}

	} 
	cout << maxVal << endl;

}

int main() {

	int n;
	cout << "Enter the total number : ";
	cin >> n;

	vector<int> nums(n);
	for (int i = 0; i < n; ++i) {
		cout << "Enter the number : ";
		cin >> nums[i];
		cout << endl;
	}

	cout << "Your largest number is : ";

	findMax(nums);

	return 0;

}
