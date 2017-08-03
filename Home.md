## HISAT-genotype 세미나

총 세개의 파트를 이루어져있고, 각각의 파트는 1시간정도 길이이고 두번씩 진행합니다.

1. HISAT2의 graph representation/index와 graph alignment
* 시간: 한국시간으로 8월 1일 화요일 밤 9시, 그리고 미국동부시간 8월 1일 화요일 오후 1시
* [Bowtie paper](https://github.com/GenoTypingStudy/Meetings/blob/master/papers/Bowtie.pdf)
* [HISAT2’s graph representation & index](http://ccb.jhu.edu/hisat-genotype/index.php/Alg:GraphIndex)
* [HISAT2's graph alignment](http://ccb.jhu.edu/hisat-genotype/index.php/Alg:GraphAlignment)
* [HISAT2 seminar1](https://github.com/GenoTypingStudy/Meetings/blob/master/papers/HISAT-genotype_Seminar1.pdf)

2. HLA typing, assembly, visualization
* 시간: 한국시간으로 8월 8일 화요일 밤 9시, 그리고 미국동부시간 8월 8일 화요일 오후 1시
* [Expectation-Maximization algorithm 1](https://github.com/GenoTypingStudy/Meetings/blob/master/papers/EM_algorithm-1.pdf), [Expectation-Maximization algorithm 2](https://github.com/GenoTypingStudy/Meetings/blob/master/papers/EMGaussianMix.pdf)
* [HISAT-genotype’s typing](http://ccb.jhu.edu/hisat-genotype/index.php/Alg:Typing)
* [HISAT-genotype’s assembly](http://ccb.jhu.edu/hisat-genotype/index.php/Alg:Assembly)
* [HISAT-genotype’s visualization](https://github.com/GenoTypingStudy/Meetings/blob/master/data/assembly_graph.NA12892.hla.A.pdf) (PDF파일이고 실제사이즈로 보시기를 권장합니다.)

3. DNA fingerprinting, 그리고 HISAT-genotype을 실제로 돌려보기
* 시간: 한국시간으로 8월 15일 화요일 밤 9시, 그리고 미국동부시간 8월 15일 화요일 오후 3시 (*오후 1시에서 3시로 바뀌었습니다.)
* DNA fingerprinting 관련 흥미로운 기사 - http://www.huffingtonpost.com/diane-dimond/searching-the-family-dna-_b_845340.html

## HISAT2 공부 자료
* http://ccb.jhu.edu/hisat-genotype/index.php/Main_Page

## 2017/7/20 미팅 요약
* HISAT-genotyping 에 대한 설명 (김대환) 다음의 gene variants a,b,c가 있다고 하자. 
* ---a--------b-------c-----
* a 와 c에 대해 이미 알고 이쓴 경우, b만을 새로운 variants로 정의하고 싶을 때,
* HISAT2의 Graphical Index의 특성을 이용 다른 방법에 비해 Mapping 성능저하가 없다.
* 서구인과 동양인의 Genotyping (HLA)에 관하여, HlA haplotype block단위로 처리하는 것에 대해 (김태형).
* Exome-based로 HLA genotyping을 하는 것에 대한 내용 (김상태).
* OptiType 이 Exome에서의 성능 언급.
* Methylation Bisulfide assay에 대해 human genome 에 대한 적용 (박봉수). 
* Proteome-Transcriptome Isoform mapper로서의 기능에 대해 질문 (김현민).
* 전문가로서 조언을 해주심 (김상태).
* FDA-competetion 에 대한 제안 .. (끊어져서 잘 못들음) (금창원).
* 자료 공유와, 구현을 위한 Cloud 시스템과 같은 것에 대한 제안 (김현민).
* Ethnic population을 고려한 Graph Assembly 의 필요성 (김지혜). 

// 놓친 부분 넣을 부분에 대하 보충 필요.


## 정리자의 의견
HISAT2개발자인 김대환님의 친절한 설명과 장점에 대한 소개.
무수히 많은 활용방안에 대한 각 전문가들의 관심과 가능한 이슈 그리고 최근 정보에대해 좋은 의견을 공유.
Hangout의 끊김문제가 있었으나 무난한 토론이었으며 그림을 통한 소통은 아주 좋았습니다.
문제는, 무엇을 중점으로 할 것인가와 누가 할 것인가에 대한 논의가 필요.


