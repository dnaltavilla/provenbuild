# Data integrity and migrations

The user's data are worth more than the program: a mistake here is almost always a P0. Test on copies, never on the originals. First of all compare the copy with the original (folder, number of items, missing files): a test on the wrong data passes without proving anything, and an incomplete copy creates errors that do not exist.

## Designing the change
- Prefer adding to transforming or deleting: it is easier to go back.
- Record the version of the data format and define what happens if an old program opens new data.
- Before an irreversible change make an automatic copy, check that it can be read and tell the user where it is.
- Run the migration as a single operation: either all of it succeeds or nothing changes. For files, write a new copy and replace the original only at the end.
- **Simultaneous access:** one migration at a time, protected by a lock that does not stay active after a sudden stop. Decide what the other copies of the program and the connected devices do meanwhile: they wait, only read, or stop with a notice.
- **Long locks:** on large archives work in batches and show the progress. Every batch must be able to start again: in this case it is the single batch that succeeds completely or not at all.
- **Old and new version together** (server, several computers, apps to be updated): proceed in separate phases, *expand and contract*. First add the new format and write to both, then convert the data, then switch to reading the new one, and delete the old one only when nobody uses it any more. A program with a single user usually does not need this.

## Tests
1. **No loss:** compare the number of items, the links and the content of a sample before and after. The absence of errors does not show that the data are intact.
2. **Earlier versions:** migrate data really created by every version still supported, also skipping intermediate versions.
3. **Difficult data:** large and empty archives, damaged items, accents and different alphabets.
4. **Interruption:** stop the process halfway and simulate a full disk and a file in use. Interrupt after every single step, including the restore of a backup. When it is opened again the data must be usable.
5. **Repetition:** starting the migration twice must not change or duplicate anything.
6. **Simultaneous use:** start two copies together and change data during the migration.
7. **Restore:** really restore the backup and use the program with those data, also in an empty folder as on a new computer: what the backup leaves out must be created again by itself. A backup that has never been restored is not yet a guarantee.
8. **Content of the backup:** check that it also includes settings, pictures and linked files, and write down what is left out.
