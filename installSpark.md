#spark安装#

##Interactive Python Shell##

Alternatively, if you prefer Python, you can use the Python shell:

    ./bin/pyspark

And run the following command, which should also return 1000:

    >>> sc.parallelize(range(1000)).count()


##source##

- spark---README.md
