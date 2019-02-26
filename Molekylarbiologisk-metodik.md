_BMA043 Molekylärbiologisk metodik_

***
[Lecture](https://github.com/bcfgothenburg/VT19/blob/master/BMA_2019.pdf)
***

## Laboration Bioinformatik 


Följande “read” kommer från en hund som sekvenserats och ser ut så här i FASTQ filen:

```
@HWI-D00457:92:C625RANXX:4:1305:7506:65895 2:N:0:TCCGGAGAGGCTCTGA
TCATAGGTCATCCACAAGTGATGTTTATGGAACCACATCGCATTGTACAGCCACTCTCGGAAGTAGGACTTGCTCCAGCGGGTCTGCTGGTTTAACCATCTGAGATACTCTATAGGCGTCTCCG
+
?ABBBGGGGGCFFGGEGEGGDF;=@GDGGGGGDGGGGGEGG<FBGFGGB@CBFGEGGEGGGG@CC1BGGGGGG@GGGGGGGGBAGEGGGGCFGGGGCCGEGGGGFGCDFFGEGG0CD.>>C@DG
```
Du ska nu använda BLAST och se om det går att hitta denna eller en liknande sekvens i en databas.  Kopiera den del som utgör sekvens och klistra in i [BLASTN](https://blast.ncbi.nlm.nih.gov/Blast.cgi?PROGRAM=blastn&PAGE_TYPE=BlastSearch&LINK_LOC=blasthome). Använd default settings. Klicka på BLAST.

> Q1. Vilken gen hamnar högst upp listan? 

> Q2. Vilken organism har högst score och bäst e-value?

> Q3. Nämn några fler organismer i toppen av listan.

Gå nu till [UCSC](https://genome.ucsc.edu/). Välj människa och använd använd ``“Tools Blat”`` i menyn. Klistra in din sekvens. Om sekvensen mappar till flera ställen välj den som har högst score. 

> Q4. Hur lik är denna sekvens från hund vid jämförelse som här med människa i %? 

Klicka på länken browser.

> Q5. Hittar du samma gen som när du använde BLASTN?

> Q6. Ligger denna sekvens i en intron eller exon? 

Zooma ut så mycket så att du ser hela genen.

> Q7. Hur många exoner har den här genen?

Leta i vänster kanten efter ``“Cons 100 Verts”``. 

> Q8. Kan du säga vilken del av genen som är mest lik, d.v.s. konserverad mellan arter?

Följande är hämtat från en vcf -fil där vi har ser genotypen för 9 individer (människa) på en position. När vi mappade alla ”reads” så användes referensen hg19:

```
14	23876365	.	C	T	273.91	.	AC=1;AF=0.056;AN=18;BaseQRankSum=1.97;ClippingRankSum=-2.300e-02;DP=259;ExcessHet=3.0103;FS=9.037;MLEAC=1;MLEAF=0.056;MQ=60.00;MQ0=0;MQRankSum=-9.050e-01;QD=9.78;ReadPosRankSum=-3.950e-01;SOR=1.250	GT:AD:DP:GQ:PL	0/0:30,0:30:87:0,87,1305	0/0:23,0:23:57:0,57,855	0/0:28,0:28:84:0,84,842	0/0:40,0:40:99:0,104,1283	0/0:27,0:27:81:0,81,834	0/0:26,0:26:72:0,72,805	0/1:16,12:28:99:308,0,372	0/0:32,0:32:90:0,90,1039	0/0:25,0:25:72:0,72,859
```

Det vi ser här är en variant där referensen har ``C`` men 1 patient vi har sekvenserat har ett ``T`` på denna position. 

> Q9. På vilken kromosom och på vilken position ligger varianten? 

> Q10. Är patienten heterozygot eller homozygot för denna variant? (Tips se föreläsning)

> Q11. Hur många reads täcker denna position hos denna patient?

Använd UCSC igen. Välj ``människa assembly hg19``.  Klicka på ``default tracks``. Skriv in kromosom och position med samma format som rutan till vänster.  Klicka på go.

Zooma ut gånger 10.

> Q12. Vilken gen ligger denna variant i? 

> Q13. Vilken aminosyra har referensen på denna position? 

> Q14. Ligger genen på ``+`` eller ``-`` strand? 

> Q15. Kommer aminosyran att ändras hos patienten? Till vilken aminosyra?
Tips: tänk på vilket ”håll genen går” när du läser sekvensen. Zooma ut så mycket så du ser introneerna.

Klicka på gennamnet ute i vänsterkanten.  

> Q16. Finns några kända sjukdomar kopplade till denna gen?

Zooma in hela vägen till din postion igen. Scrolla ner och välj under rubriken Variation ``All SNPs(150) dense``. Klicka refresh.

> Q17. Finns det någon känd SNP på denna position?

Klicka på SNPen. Du får först ett rs-nummer ute i vänsterkant. Klicka på detta.

> Q18. Vilken allele frekvens har i så fall varianten i den testade befolkningen?

Zooma nu ut så du har 600 baser i fönstret.  I menyn välj ``view – DNA`` och klicka på ``get DNA``.
Vi vill veta om fler patienter har denna variant. Därför ska du nu designa primers så att vi kan amplifiera den här sekvensen.

Klistra in sekvensen i detta program: [Primer3](http://bioinfo.ut.ee/primer3-0.4.0/). Klicka ``Pick Primers``.
Välj några av de föreslagna primers. 

> Q19. Kolla först varje primer för sig med BLAT så att de är unika, d.v.s bara binder på ett ställe i genomet.

Använd sedan ``Tools – In Silico PCR`` och klistra in både forward (left) och reverse (right) primer. Tänk på att kontrollera att din SNP kommer att amplifieras. 

> Q20. Visa resultat för läraren när du är nöjd

***
### [Home](https://github.com/bcfgothenburg/VT19/wiki)
***

_Modified by Katarina Truvé, 2019._ 
_Developed by Tore Samuelsson_



