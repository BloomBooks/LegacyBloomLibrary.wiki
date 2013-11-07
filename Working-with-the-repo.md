This page summarizes the key processes involved in contributing to Bloom.

# Getting a local repo to work with

1. Fork the repo. For example, using the test repo, I went to https://github.com/BloomBooks/testBloom and clicked the Fork button in the top right. It will offer various options for where to fork to; one should be your own user name. Choose that.

2. This will produce a new clone; mine is at https://github.com/JohnThomson/testBloom. This is the version you can directly push to without affecting anyone else.

3. Make a local clone on your computer. Open a git bash window and cd to the desired root directory (I use c:/palasoGit). Copy the url of your personal clone and issue a command like this:

    git clone https://github.com/JohnThomson/testBloom

# Submitting a change

1. Make some change. I added a comment to BloomChorusRules.cs.

2. Commit the change locally. (For example: In the dos window, cd testBloom, then git gui. Enter a comment, stage changed, commit.)

3. Push the change (to the appropriate branch of origin. I just used the Push button in git gui, took the defaults. You will need to know your username and password on github. There is probably a way to configure things so it always knows this.)

4. Go back to the browser on your repo (e.g., https://github.com/JohnThomson/testBloom). You may need to refresh. At the top of the list of files in the center, you should see the description of your commit.

5. Click the label for your change. This takes you to a page where you can see it. On the right is a vertical row of icons. The second from the top is 'pull requests'. Click this.

6. Click "New Pull Request", "Click to create a pull request for this comparison", and "Send Pull Request".

# Responding to a pull request

After step 6 above, you are already at a page (e.g., https://github.com/BloomBooks/testBloom/pull/4) where you can work on the pull request. If you are satisfied, and have the privilege, just click "Merge Pull Request".

You can also comment on the change as a whole, or click the little "diff" link in the yellow box at the bottom to get to where you can make inline comments on the diffs (using the little + icon to the left of any line you hover over).