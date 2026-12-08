Educational English in Green Line G9 compared with general, spoken and news English
Study by Imen Abdelhak and Ahmet Şadan Kutay Kendirli

For the independent replication edition, download the provided .zip package, preferably extract it to your preferred working environment for the project, and begin with START_HERE.txt. ANTCONC_WALKTHROUGH.txt covers a desktop replication. RESULTS_MAP.txt locates each reported table.

1. What is compared

The German targets are Green Line 1 G9 (Grade 5) and Green Line 4 G9 (Grade 8). THiNK 1 (A2) and 2 (B1) are secondary international textbook benchmarks. The general references are authentic samples: the four-register BNC Baby and the eight-register COCA public linear-text sample. BNC demographic conversation, US Switchboard telephone conversations and country-filtered UK and US 2024 NOW news supply different registers of exposure. BNC and COCA fiction are further reading comparisons. BNC/COCA academic prose and COCA magazine figures are available for sensitivity. Every comparison uses a named source. A pupil's actual exposure and learning were not observed.

2. Start on your own computer

Cologne_Frequency_Replication_Guide.docx gives a short, independent worksheet. Make one local copy of the ZIP for each researcher. Extract the entire folder before running a script. In a terminal, open the extracted Cologne_Frequency_Replay directory. Use Python 3.10 or later; the core analysis runs with Python's standard library. In the commands below use “py -3” for “python” on Windows and “python3” on macOS or Linux if that is the Python 3 launcher. Optional re-OCR needs the extra tools noted in textbooks/SOURCE_SELECTION.txt.

  python replay.py offline

This checks the supplied files against the frozen SHA-256 manifest, tokenizes each text, compares every book/word count with its frequency table, and reconstructs the book-word counts from the normalized AntConc files. It checks every coverage numerator and percentage from document-specific reference band totals, every TV profile distance from stored L1 components and the independently recounted mass, and comparisons between German and Cambridge books directly from their words. It verifies every form count and document range against all four AntConc desktop exports and reconstructs the textbook structure tables. This route can be used without internet after download. The compact reference aggregates derive from the source run. The offline checks do not reacquire the source corpora.

  python replay.py full

This also downloads the source archives, processes their text and verifies source digests, recomputes bands and reference feature frequencies, all 14 frequency tables, the supplementary parent-list coverage check, the two sets of 399-draw benchmarks, and the structural results. Source archives and full local frequency vectors stay on your own computer. It writes under local/ and preserves the published results. To reuse previously downloaded sources or keep two independent reruns in different locations:

  python replay.py full --cache "/path/to/archives" --work "/path/to/my_results"

Full replay needs access to the distributors once. Follow the source terms at their websites. If a web host blocks an automatic download, obtain the specified version directly, save it in the cache using the filenames below, then rerun the same command. A checksum mismatch means that different bytes have been supplied. The COCA loader and register loader give the expected digest and acquisition route. Most rerun time is spent on the spoken/written text and reference draws. Close unrelated applications if memory is constrained.

  coca.zip, cocasrc.zip           general/README.txt, official COCA public sample
  bnc.zip                         register/method/REGISTER_README.txt, Oxford BNC Baby
  now-text-2024.zip, now-sources.zip      same README, NOW distribution
  swda.zip                        same README, pinned Switchboard Dialog Act release
  all.num.gz, wordFrequency.xlsx  general/README.txt, parent-corpus benchmark tables

3. Audit the German and Cambridge data

Start with textbooks/documents.csv. Each row points to one UTF-8 input, book, unit, genre, printed and PDF page, title and inclusion boundary. The original source and transcript digests are there. The 45 study texts in textbooks/texts/ have one turn per dialogue line and one paragraph per reading line. The four books supplied 29 complete dialogues (380 turns) plus 16 reading passages. textbooks/SOURCE_SELECTION.txt gives the complete selection rule and the source-specific exclusions. Screening records under textbooks/screening/ include pages where nothing was retained. Locate each reading and dialogue in your own acquired edition to repeat the transcription.

All analytical scripts load the same tokenizer from shared/lexical.py. It lowercases and normalizes apostrophes, reunites detached standard clitics within a line, extracts Unicode alphabetic forms with internal apostrophes, splits hyphens, and omits punctuation and numbers. Inflected forms remain distinct. The transcription includes the original unnormalised punctuation for contextual review. As an additional check run:

  python textbooks/verify_texts.py
  python analysis/kwic.py yeah --book GL4 --genre dialogue --out my_yeah.csv

The example produces five contexts with the book, source page and turn line. Each person can run it separately and compare the five locations with the source pages. Change the search form, for example to my or the, to review different results.

4. Reproduce classroom frequencies in AntConc 4.4.2

In Corpus Manager, open Corpus Builder (Files). Add the directory textbooks/antconc_tokens/GL1 and include both genre subdirectories, or add their eight TXT files directly. The canonical files contain one normalized study word per line. Open the token-definition settings, select Character Classes, enable Letters and append the straight ASCII apostrophe ('). Apply and create a corpus; activate it as the target. Open Word, leave the query blank, set Min. Freq and Min. Range to 1, keep metadata filters off and select Start. Change Page Size from 100 hits to All hits, then use File > Save Current Tab Results (Ctrl+S) for the complete tab-delimited UTF-8 table. Green Line 1 should have 1,241 word tokens and 397 distinct forms. The form 'the' should have 35 occurrences and 'and' should have 31. The form it's should have 13 occurrences. Repeat with GL4, TH1 or TH2 or select only that book's dialogue/reading files. To examine original turns, use the matching file in textbooks/texts and the script above. A normalized one-word-per-line export is ideal for checking counts but does not preserve the printed turn layout. Simple file imports may use a different apostrophe tokenizer, so verify all controls before comparing lists.

5. Measures and denominators

Band coverage = 100 times the number of textbook word tokens belonging to the source reference's top K observed forms divided by the textbook token total. K is 100, 1,000 or 5,000. For each source order distinct lowercase forms first by descending count, then alphabetically for ties. The top list is determined separately in each reference. This measures concentration of running text in a reference's most frequent word forms. It is not a vocabulary-size estimate. Reference self-coverage appears in results/reference_band_baselines.csv. In the supplementary results/full_parent_bands.csv, different tokenization, the alphabetic denominator and the released parent list's truncation are retained explicitly. Consult general/README.txt before comparing the two types of result.

For profile distances we select a single common vocabulary from the two general reference samples. Give BNC Baby and COCA equal weight: add their relative frequencies for each form and order by decreasing sum, breaking ties alphabetically. Use 100 such forms (sensitivity: 50 and 200) plus one OTHER category that sums all remaining forms. fixed_features.csv in derived lists the jointly selected forms alphabetically within bands. It is not a ranked list from one corpus. Total variation in percentage points is half the sum of absolute differences in percentage frequencies across all categories, including OTHER. A value of 0 means the proportions are identical at this resolution. Higher values indicate a larger difference. Equal total probabilities are conserved. The internal lexical composition of OTHER is not measured. An absolute TV value has no built-in pass or fail boundary for schooling.

Each book and each genre contributes all selected words to its pooled profile. Series totals pool books by observed word count. Equal-genre sensitivity gives the two observed book genres equal weights irrespective of length. Reference differences in composition, period and medium remain. form_contrasts.csv gives the five highest and five lowest deviations per 1,000 textbook tokens among the 100 common forms; these are descriptive corpus frequency differences. Leave-one-document-out recalculates the entire ratio/vector after every single omission and reports the range: no individual speaker or learner is resampled.

6. Size-matched reference checks

The TV benchmark is under calibration/. Within each of six reference registers, independent source documents were ordered by a stable SHA-256 key; the first floor(N/5) documents form the available block pool. Remaining documents provide the fixed reference frequency estimate (“centroid”). For every book or series and genre, a replicate contains one contiguous block of exactly the study-token length of EACH relevant textbook document. All possible positions within sufficiently long held-out documents have equal probability; repeated or overlapping positions are possible across draws, and a block never crosses a document boundary. The corpus-provided Oxford demographic XML documents can span more than one conversation. Source text releases may omit portions of origin texts. The fixed feature inventory is defined by the general BNC/COCA samples before these within-register comparisons; vocabulary selection is separate from centroid estimation.

Read calibration/by_book_and_register.csv. The observed and simulated TV100 values both use the same training-only centroid; they can differ slightly from the full-reference distance in results/reference_profile_distance.csv. The two central quantiles are interpolated at 2.5% and 97.5% of 399 draws. These are descriptive resampling envelopes under a specified source, passage length and selection rule. They are not population confidence intervals or tests of educational adequacy. Each draw is in calibration/reference_draws.csv. source_partition.csv identifies which documents supplied the centroid and which supplied candidate blocks. For the distinct MATTR50, turn and sentence checks, see structure/README.txt. Here are the exact separate commands after acquisition:

  python analysis/calibrate.py --cache local/archives --work local/calibration_cache --out local/calibration
  python structure/length_benchmark.py --books textbooks --out local/my_structure --reference-draws --register-script register/method/build_registers.py --cache local/archives --coca-script general/build_coca.py --coca-zip local/archives/coca.zip
  python structure/reading_segments.py --books textbooks --out local/my_structure

7. Result locations

  results/book_inventory.csv                     books and published genres
  results/document_counts.csv                    source locations, counts and hashes
  results/textbook_word_counts.csv                word counts in each textbook document
  results/reference_summary.csv                  corpus sample sizes and source count hashes
  results/reference_band_coverage.csv             token coverage by general and register references
  results/reference_band_baselines.csv            reference coverage by its own high-frequency forms
  results/reference_profile_distance.csv          common-feature profile distances
  results/form_contrasts.csv                      which common forms account for differences
  results/german_cambridge_gaps_to_primary.csv    which series is closer to each primary reference
  results/cambridge_secondary_distances.csv       German samples directly against both THiNK levels and series
  results/paired_reference_distances.csv          UK/US pairs within register
  results/authentic_reference_pair_distances.csv  reference-to-reference profile distances
  results/equal_genre_sensitivity.csv             balanced reading/dialogue sensitivity
  results/leave_one_document_out.csv              sample dependence
  results/full_parent_bands.csv                   supplementary full-corpus frequency-list check
  antconc_evidence/                               four complete AntConc Word exports with file ranges
  sources/                                        verified bibliography and link check
  structure/results/                             diversity, turns, reading punctuation segments and draws
  calibration/                                    held-out distance benchmarks and all draws

All observed text comes from the registered sources. Every analyst can review the decisions from the pages and sources listed here. New books or a change to the sampling rule require a fresh dated selection ledger, transcripts, study group configuration, source rebuild and clearly labelled new outputs; keep this release intact to verify these results.
