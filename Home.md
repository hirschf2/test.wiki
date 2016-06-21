Fork the SubscriptionsCommon to your own repository

>git clone https://githubext.deere.com/YOUR_NAME/SubscriptionsCommon.git
	Note: Change https to ssh above

>git remote add upstream https://githubext.deere.com/OBAMobileApps/SubscriptionsCommon.git
	Note: Change https to ssh above
		use: "git remote -v" to make sure you have your remote, and upstream repositories 

run: >scripts/build_setup.sh

run: >rake clean_build_test
	Note: if setup fails, run: tail -f setup.log to view the error

	Note: if error says opencv is not installed, run:	brew tap homebrew/science
														brew install opencv

	Note: if opencv is installed but build fails, follow the steps below:
		'''''
		brew uninstall --force opencv
		rm /usr/local/bin/libpng-config
		brew link --overwrite libpng
		brew install opencv
		'''''

run: >scripts/build_oneapp_calabash.sh
	Note: if build hands, try: sudo gem install cocoapods
	and run: >rvm get head
			 >bundle install
	Note: if install hangs here trying to fetch baloo.git (can view running: tail -f setup.log) navigate to your USER/.rvm/
		run: >rm -rf gems/ruby-2.2.3/cache/bundler/git/baloo-829474b3489e4882027c7f66b198f728ee9c9114/
		Try: >bundle install

	Note: If error "linker command failed with exit code 1 (use -v to see invocation)" is given, 
		run: >open Subscriptions.xcworkspace/

run: >bundle exec cucumber features/oneapp.feature
	Note: depending on the status of the tests, this should pass. However, due to some bugs/flaky tests it may fail

	Note: If output shows multiple errors:		Failing Scenarios:
												cucumber features/oneapp.feature:4 # Scenario: Downloading Subscriptions - Displaying Subscriptions from MyJD
												cucumber features/oneapp.feature:13 # Scenario: Manual Refresh of Subscriptions - MyJD available
        										This test ensures the automatic download of subscriptions happens before
        										tapping the refresh button so that we can confidently assert that 
        										subscriptions were downloaded as a result of the refresh button being tapped
												cucumber features/oneapp.feature:30 # Scenario: Persist subscriptions
												cucumber features/oneapp.feature:41 # Scenario: Connect to WDS
												cucumber features/oneapp.feature:54 # Scenario: Activate WDS

		run: >rake calabash_build (in the OneApp directory)
			Note: if presented with a pod update error,
				run: > pod install