## Prerequisites: 

- [git] (http://code.google.com/p/msysgit/) is setup and in your Windows PATH
- ruby is installed and in your Windows PATH
- nokogiri, rubyzip, mustache, and aws-s3 gems are installed.
- MSBuild.exe (v3.5) is in your Windows PATH

## Steps
1.  Determine your release tag; it should have the format vN.N.N (e.g. v1.0.2).  In the following steps, we'll call it `<TAGNAME>`.

2. Update RELEASE_NOTES.md with your new version details and check it in.

3. Make sure you are on master and have the most recent revision:

        git checkout master
        git pull

4. Run this script.  You'll need to the Amazon S3 keys.

        package_release.bat <TAGNAME> <S3_ACCESS_KEY> <S3_SECRET_KEY>

    This script will update the downloads page, create the tag, build, package, and upload QuickFIX/n to the web.

5. Push the tag:
    
        git push origin master <TAGNAME>

6. Finally, [deploy the website](quickfixn/wiki/Deploying-the-website).
