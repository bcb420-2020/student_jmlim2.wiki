__TOC__
=Assignment 2=
===Objective===
*Finish the assignment 2
*Non-threshold gene list and Enrichment
Time estimated: 15hrs ; taken: 40hrs 
Date started: 02/28/2020; date completed: 03/03/2020  
===Progress===
* Rank the file and save it
<source = "R">
#Compute ranks
qlf_output_hits_withgn[,"rank"] <- log(qlf_output_hits_withgn$PValue, base = 10)*
                                   sign(qlf_output_hits_withgn$logFC)

#Sort table by ranks
qlf_output_hits_withgn <- qlf_output_hits_withgn[order(qlf_output_hits_withgn$rank, decreasing = TRUE),]

#Remove any gene that don't have hgnc_symbol or label as NA
qlf_output_hits_withgns <- qlf_output_hits_withgn[!(nchar(qlf_output_hits_withgn$hgnc_symbol) == 0),]
qlf_output_hits_withgns <- qlf_output_hits_withgns[!is.na(qlf_output_hits_withgns$hgnc_symbol),]

#Create dataframe that only contain hgnc symbol and rank
qlf_output_hits_withgns <- qlf_output_hits_withgns[,c("hgnc_symbol", "rank")]
</source>

===Conclusion===
*
==Notes and References==
[https://github.com/bcb420-2020/student_jmlim2/wiki '''Category:BCH420-2020_Journal''']