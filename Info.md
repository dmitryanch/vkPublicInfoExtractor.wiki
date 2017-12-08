# General

Simple python implementation of public info extractor from vk.com by user_id

# Dependencies

pip install vk
pip install gzip
pip install json
pip install json_lines

# Usage

# creating instance of extractor
extractor = vkExtractor()

# assigning extracted data to variable
data = extractor.extract_info(some_user_id)

# saving data to compressed file 
extr.write_jl_gz('some_file_path.jl.gz', data) 

# or saving data to file as it is
extr.write_jl('some_file_path.jl', data) 