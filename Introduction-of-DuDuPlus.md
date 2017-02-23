Yet another dependency parser in C++

# DuDuPlus

DuDuPlus is a tool package for Chinese word-segmentation, POS tagging and dependency parsing.

## Members

Wenliang Chen, Min Zhang, Zhenghua Li (Soochow University)

## News

To release a new version which achieves 93.77 (UAS) on English!

## Features

* Achieve the best reported score for Chinese Penn Treebank V4/5 (~ 2012.9.18).
 CTB4: UAS=88.00++; CTB5: UAS=83.00+ (Given word-based sentences)
* Achieve the state-of-the-art performance for English.
PTB: UAS=93.4
* Support subtree-based and cluster-based features (Chen et. al EMNLP2009).
* Support k-best output with scores.
* Can achieve better performance than MSTParser with the supervised learning setting.
* Can support part-of-speech tagging.
* Can perform segmentation, tagging and parsing at once given raw sentences.
* If you want to try our parser, please visit DuDuPlusHome or send an email to chenwenliang (at) gmail.com

## 中文简介

DuDuPlus是一个中文语言分析器：分词，词性标注和依存分析。

## 项目组成员

陈文亮，张民，李正华 （苏州大学）

## 主要特点

* 在中文宾大树库4.0/5.0上，取得目前(2012.9.18)为止最好的性能。
CTB4: UAS=88.00++; CTB5: UAS=83.00+(假定分词正确)
* 在英文宾大树库上，也取得很好的性能。
PTB: UAS=93.4
* 支持基于subtree和cluster的特征(参看Chen et. al EMNLP2009)
* 如果你想试用DuDuPlus，请直接访问DuDuPlusHome 或 发电子邮件到chenwenliang (at) gmail.com。谢谢

## Related Publications

If you would like to check more details about this tool, please check the following papers:

* Wenliang Chen, Jun'ichi Kazama, Kiyotaka Uchimoto, and Kentaro Torisawa. Exploiting Subtrees in Auto-Parsed Data to Improve Dependency Parsing, Computational Intelligence Journal, Vol. 28, No. 3, pp426-451, Auguest 2012.J Available at (http://dx.doi.org/10.1111/j.1467-8640.2012.00451.x or http://onlinelibrary.wiley.com/doi/10.1111/coin.2012.28.issue-3/issuetoc) (Extended version of Chen et al. EMNLP2009)

