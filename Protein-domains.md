_**NOTE**_   
_please send email to us (evolgenius.team@gmail.com) if you have any questions; attach your datasets and trees if necessary._

The following topics will be covered in this section:

1. Automatic retrieval of domain annotations from PFAM
1. The contents of protein domain annotations
1. Available modifiers for the control of visualizations
1. Known issues

## Get started

To upload a dataset for domain annotations, user can simply go to the "Annotation upload" tab, and click the "protein domain" icon:

![](https://www.evernote.com/shard/s130/sh/6c2d37dc-aa80-4dd3-b13c-ad5ee1a239cd/d879ae6c98b2f2872ec3a912b9213dba/res/e15034b7-0fd9-4f06-a0a5-ad2376c9a023/skitch.png)

A dialogbox will then appear:

![](https://www.evernote.com/shard/s130/sh/219102ef-6d90-460e-bbbd-0494d911a184/5a8d20494b24d51cb829c8154af72c66/res/83643e11-6534-4a09-886c-eca3ee482703/skitch.png)

User can choose to either copy and paste the contents of the dataset by hand, upload from a text file, or retrieve automatically from public resources like PFAM.

## Fetch domain annotations from PFAM automatically

To retrieve domains automatically from PFAM, user can simply click the green button "retrieve data from PFAM" (see figure above).

EvolView uses leaf names of current active tree to query PFAM database using the PFAM URL API. For example, if a leaf name is "KLF9_HUMAN", the URL to retrieve data will look like:

> http://pfam.xfam.org/protein/KLF9_HUMAN?output=xml

The retrieved data is in XML format, as shown bellow:

`                  <xml version="1.0" encoding="UTF-8">`
`<!-- information on UniProt entry Q13886 (KLF9_HUMAN), generated: 12:24:51 15-May-2012 -->`
`<pfam xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"`
      `xmlns="http://pfam.sanger.ac.uk/"`
      `xsi:schemaLocation="http://pfam.sanger.ac.uk/`
                          `http://pfam.sanger.ac.uk/static/documents/schemas/protein.xsd"`
      `release="26.0" `
      `release_date="2011-11-17">`
  `<entry entry_type="sequence" db="uniprot" db_release="2011_06" accession="Q13886" id="KLF9_HUMAN">`
    `<description>`
`<![CDATA[`
`Krueppel-like factor 9`
`]]>`
    `</description>`
    `<taxonomy tax_id="9606" species_name="Homo sapiens (Human)">Eukaryota; Metazoa; Chordata; Craniata; Vertebrata; Euteleostomi; Mammalia; Eutheria; Euarchontoglires; Primates; Haplorrhini; Catarrhini; Hominidae; Homo.</taxonomy>`
    `<sequence length="244" md5="c97fb18568b42285ca3d528c6af3bd36" crc64="2D1B5A5BB9D42221" version="1">MSAAAYMDFVAAQCLVSISNRAAVPEHGVAPDAERLRLPEREVTKEHGDPGDTWKDYCTLVTIAKSLLDLNKYRPIQTPSVCSDSLESPDEDMGSDSDVTTESGSSPSHSPEERQDPGSAPSPLSLLHPGVAAKGKHASEKRHKCPYSGCGKVYGKSSHLKAHYRVHTGERPFPCTWPDCLKKFSRSDELTRHYRTHTGEKQFRCPLCEKRFMRSDHLTKHARRHTEFHPSMIKRSKKALANAL</sequence>`
    `<matches>`
      `<match accession="PF13465" id="zf-H2C2_2" type="Pfam-A">`
        `<location start="189" end="212" ali_start="190" ali_end="212" `
`hmm_start="2" hmm_end="24" evalue="5.4e-05" bitscore="32.80" />`
      `</match>`
      `<match accession="PF13465" id="zf-H2C2_2" type="Pfam-A">`
        `<location start="159" end="186" ali_start="159" ali_end="186" hmm_start="1" hmm_end="26" evalue="0.0036" bitscore="27.00" />`
      `</match>`
      `<match accession="PB021241" id="Pfam-B_21241" type="Pfam-B">`
        `<location start="1" end="158" />`
      `</match>`
    `</matches>`
  `</entry>`
`</pfam>`