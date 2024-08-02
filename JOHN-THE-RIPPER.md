1. To set password for zip file using this command zip --password 1223 file.zip file.txt

2. To extract the file in hashes using this command zip2john file.zip > zip_hash.txt

3. To attack the zip file using this command. john --format=zip zip1.hash.txt

4. Finding the password using this command john -show zip1.hash.txt