This page is currently in development (as well as the source code for this)

will explain the process using commoncrawl.org as an example

```
pip3 install awscli
aws s3 ls --recursive s3://commoncrawl/crawl-data/CC-NEWS/ --no-sign-request
```

# attempt 2
```
aws s3 ls --recursive s3://commoncrawl/crawl-data/CC-NEWS/ --no-sign-request
```
Simply append any of the returned paths to `https://commoncrawl.s3.amazonaws.com/` to download the warc file.
```
wget https://commoncrawl.s3.amazonaws.com/crawl-data/CC-NEWS/2017/05/CC-NEWS-20170526201425-00088.warc.gz
gunzip *.warc.gz
```


# useful information
* https://www.bellingcat.com/resources/2015/08/13/using-python-to-mine-common-crawl/
* https://commoncrawl.org/2016/10/news-dataset-available/
* 