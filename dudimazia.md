# Fonts_Handler

## Importing Libraries
```python
import numpy as np
import os
import tensorflow as tf
import logging
import argparse
import tqdm
```

# Imports
```python
from utils import verify_dir, verify_file, load_and_prepare_csv_data, load_data_dict, ignore_cases, chars_dict, d
from utils import normalize_vector, calculate_distance, warp_rect, calculate_mean_vector
from model_utils import load_model
from images_utils import load_batch
from thresholds_utils import ThresholdUtils

logging.basicConfig(format='[%(asctime)s.%(msecs)03d][%(levelname)-s] %(message)s', level=logging.DEBUG, datefmt='%Y-%m-%d|%H:%M:%S')
```

```python
class FontsHandler:
    def __init__(
            self,
            model_file=r'models\fonts_all_vector_v3.h5',
            backbone='resnet_v2',
            output_dir='data_dir',
            dataset_file='fonts_dataset.npy',
            debug=False
    ):
        os.environ['TF_FORCE_GPU_ALLOW_GROWTH'] = 'true'
        self.debug = debug
        self.backbone = backbone
        self.output_dir = output_dir
        self.dataset_file = os.path.join(output_dir, dataset_file)
        if self.dataset_file is None or verify_file(self.dataset_file, exit_mode=False) is None:
            logging.warning('data_file is not existed, creating new data_dict..')
            self.data_dict = {}
        else:
            self.data_dict = load_data_dict(self.dataset_file)
        self.model, self.preprocess = load_model(verify_file(model_file), self.backbone)

        if self.output_dir != '':
            os.makedirs(self.output_dir, exist_ok=True)

        self.thu = ThresholdUtils(debug=self.debug)
        self.th_limit = 0.88

        self.chars = [
            'A', 'B', 'C', 'D', 'E', 'F', 'G', 'H', 'I', 'J', 'K', 'L', 'M', 'N', 'O', 'P', 'Q', 'R', 'S', 'T', 'U',
            'V', 'W', 'X', 'Y', 'Z',
            'a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'j', 'k', 'l', 'm', 'n', 'o', 'p', 'q', 'r', 's', 't', 'u',
            'v', 'w', 'x', 'y', 'z',
            '0', '1', '2', '3', '4', '5', '6', '7', '8', '9'
        ]
        self.linked_clusters = {}

        # Squeeze data section:
        self.relevant_keys = ['th', 'w', 'h', 'w_std', 'h_std', 'mean_vector', 'cluster_idx', 'n_samples']

        logging.debug('Init FontsHandler done.')
        return

    def load_data(self, data_dir, csv_file, cert=None, mask=None, src=None, field=None, char=None, second_dir_src=None, second_csv_src=None):
        csv_data = load_and_prepare_csv_data(data_dir, csv_file)
        logging.info('CSV Data loaded: %s' % str(csv_data.shape))
        if second_csv_src is not None:
            second_csv_data = load_and_prepare_csv_data(second_dir_src, second_csv_src)
            csv_data = np.append(csv_data, second_csv_data, axis=0)
            logging.info('csv_data merged with second_csv_data: %s' % str(csv_data.shape))
        if mask is not None:
            mask_idxs = np.where(csv_data[:, d['mask']] == mask)[0]
            csv_data = csv_data[mask_idxs]
            logging.debug('csv_data filtered by mask %s: %s' % (mask, str(csv_data.shape)))
        elif second_csv_src is not None:  # TODO: Push to git and Verify
            temp_data = []
            u_masks = np.unique(second_csv_data[:, d['mask']])
            for temp_mask in u_masks:
                mask_idxs = np.where(csv_data[:, d['mask']] == temp_mask)[0]
                mask_data = csv_data[mask_idxs]
                if len(temp_data) == 0:
                    temp_data = mask_data
                else:
                    temp_data = np.append(temp_data, mask_data, axis=0)
            csv_data = temp_data
            logging.debug('csv_data filtered by %d u_masks: %s' % (len(u_masks), str(csv_data.shape)))
        if cert is not None:
            cert_idxs = np.array([idx for idx, x in enumerate(csv_data[:, d['file_path']]) if cert in x])
            csv_data = csv_data[cert_idxs]
            logging.debug('csv_data filtered by cert %s: %s' % (cert, str(csv_data.shape)))
        if src is not None:
            src_idxs = np.where(csv_data[:, d['src']] == src)[0]
            csv_data = csv_data[src_idxs]
            logging.debug('csv_data filtered by src %s: %s' % (src, str(csv_data.shape)))
        if field is not None:
            field_idxs = np.where(csv_data[:, d['field']] == field)[0]
            csv_data = csv_data[field_idxs]
            logging.debug('csv_data filtered by field %s: %s' % (field, str(csv_data.shape)))
        if char is not None:
            char_idxs = np.where(csv_data[:, d['char']] == char)[0]
            csv_data = csv_data[char_idxs]
            logging.debug('csv_data filtered by char %s: %s' % (char, str(csv_data.shape)))
        if len(csv_data) == 0:
            logging.warning('no available data in `csv_data`')
        logging.debug('csv_data is ready for run.')
        return csv_data

    def predict_batch(self, images, chars):
        chars_labels = np.array([chars_dict[x] for x in chars])
        response = self.model.predict_on_batch([tf.convert_to_tensor(images, dtype=tf.float32), chars_labels])
        return response

    def load_inference_images(self, batch_data, char, mask, src, field, augment=False, short_augment=False):
        inference_images, relevant_idxs = load_batch(batch_data, return_idxs=True, noise_mode=False)
        inference_chars = batch_data[relevant_idxs, d['char']]
        n_samples = len(inference_images)
        if len(inference_images) == 0:
            return None, None, None, None

        self.data_dict[char][mask][src][field] = {}

        if augment:
            augmented_images, a_relevant_idxs = load_batch(
                batch_data[relevant_idxs], return_idxs=True, noise_mode=False, augment=True, short_aug=short_augment
            )
            f = int(len(a_relevant_idxs) / len(relevant_idxs))
            a_data = np.repeat(batch_data[relevant_idxs, d['char']], f)
            if len(batch_data) > 2000:  # If there are a lot of samples, reduce by half:
                iidxs = np.arange(len(augmented_images))
                np.random.shuffle(iidxs)
                augmented_images = augmented_images[iidxs[:int(len(batch_data) / 2)]]
                a_data = a_data[iidxs[:int(len(batch_data) / 2)]]
            inference_images = np.append(inference_images, augmented_images, axis=0)
            inference_chars = np.append(inference_chars, a_data, axis=0)
        else:
            f = 1.5

        return inference_images, inference_chars, n_samples, f

    def produce_vectors(self, images, chars):
```

## Preprocess images:
```python
        images = self.preprocess(images)
```
## Predict images:
```python
        vectors = self.predict_batch(images, chars)
        vectors = normalize_vector(vectors)
        return vectors

    def update_data_dict(self, char, mask, src, field, vectors, images, n_samples, f, data, permissive_th=False):
        if self.debug: logging.debug('Learn [%s][%s][%s]:' % (mask, src, field))
        mean_vector = calculate_mean_vector(vectors)
        v_distances = calculate_distance(vectors, mean_vector, axis=1)
        if permissive_th:
            sample_th = self.thu.set_threshold(v_distances, char, success_rate=0.94, f=f / 1.5)
        else:
            sample_th = self.thu.set_threshold(v_distances, char, f=f / 1.5)
        self.data_dict[char][mask][src][field]['mean_image'] = np.mean(images, axis=0)
        self.data_dict[char][mask][src][field]['n_samples'] = n_samples
        self.data_dict[char][mask][src][field]['th'] = sample_th
        if data.shape[-1] - 1 >= d['matrix'][-1]:
            brects = np.array([[int(y) for y in x.split(' ')] for x in data[:, d['rect']]])
            matrices = data[:, d['matrix']].astype(float).reshape(len(data), 3, 3)
            brects = warp_rect(brects, matrices)
            self.data_dict[char][mask][src][field]['w'] = np.mean(brects[:, 2])
            self.data_dict[char][mask][src][field]['h'] = np.mean(brects[:, 3])
            self.data_dict[char][mask][src][field]['w_std'] = np.std(brects[:, 2])
            self.data_dict[char][mask][src][field]['h_std'] = np.std(brects[:, 3])
        self.data_dict[char][mask][src][field]['mean_vector'] = mean_vector
        return

    def learn_data(self, csv_data, reset_dict=False, skip_existed_mask=False, reset_mask_data=True, augment=False, short_augment=False, permissive_th=False):
        u_chars = np.unique(csv_data[:, d['char']])
        u_chars = np.intersect1d(u_chars, self.chars)
        for char in tqdm.tqdm(u_chars, desc='Masks process', disable=self.debug):
            if self.debug: logging.debug('Writing char %s:' % char)
            if reset_dict and char not in self.data_dict.keys():
                logging.error('[%s] not in data_dict: %s' % (char, self.data_dict.keys()))
                continue
            elif reset_dict:
                self.data_dict[char] = {}
```

## Get indices of char instances:
            ```python
            c_idxs = np.where(csv_data[:, d['char']] == char)[0]
            char_data = csv_data[c_idxs]
```
# Available unique masks for this char:
            ```python
            u_masks = np.unique(char_data[:, d['mask']])
            for mask in u_masks:
                if mask in self.data_dict[char].keys():
                    if skip_existed_mask:
                        logging.info('Skipping existed mask %s' % mask)
                        continue
                    elif reset_mask_data:
                        logging.warning('Reset %s from data dict' % mask)
                        self.data_dict[char][mask] = {}
                    else:
                         if self.debug: logging.debug('Updating mask %s' % mask)
                else:
                    self.data_dict[char][mask] = {}

                m_idxs = np.where(char_data[:, d['mask']] == mask)[0]
                mask_data = char_data[m_idxs]
```
### Remove specific certs according to dbrefs list:
                ```python
                certs_ids = [x.split('\\')[-1].split('_')[0] for x in mask_data[:, d['file_path']]]
                remove_idxs = []
                for r_idx, cert_id in enumerate(certs_ids):
                    if cert_id in ignore_cases:
                        remove_idxs.append(r_idx)
                if len(remove_idxs) > 0:
                    mask_data = np.delete(mask_data, remove_idxs, axis=0)
                ###

                u_srcs = np.unique(mask_data[:, d['src']])
                for src in u_srcs:
                ```

## Unique fields for each mask:
```python
                    s_idxs = np.where(mask_data[:, d['src']] == src)[0]
                    src_data = mask_data[s_idxs]
                    if src not in self.data_dict[char][mask].keys():
                        self.data_dict[char][mask][src] = {}

                    if src == 'Mrz':  # in Mrz all the fields are the same font:
                        field = 'Any'
                        inference_images, inference_chars, n_samples, f = self.load_inference_images(src_data, char, mask, src, field, augment=augment, short_augment=short_augment)
                        if inference_images is None:
                            continue

                        vectors = self.produce_vectors(inference_images, inference_chars)
                        self.update_data_dict(char, mask, src, field, vectors, inference_images, n_samples, f, src_data, permissive_th=permissive_th)

                    else:  # if src != 'Mrz':
                        u_fields = np.unique(src_data[:, d['field']])
                        for field in u_fields:
                            if field not in self.data_dict[char][mask][src].keys():
                                self.data_dict[char][mask][src][field] = {}
                            f_idxs = np.where(src_data[:, d['field']] == field)[0]
                            field_data = src_data[f_idxs]
                            if len(field_data) == 0:
                                continue

                            inference_images, inference_chars, n_samples, f = self.load_inference_images(field_data, char, mask, src, field, augment=augment, short_augment=short_augment)
                            if inference_images is None:
                                continue

                            vectors = self.produce_vectors(inference_images, inference_chars)
                            self.update_data_dict(char, mask, src, field, vectors, inference_images, n_samples, f, field_data, permissive_th=permissive_th)

        logging.info('Writing data dictionary done.')
        return

    def verify_data_dict(self):
        """
        verify if there are empty sections in the data_dict and delete them
        :return:
        """
        for char in self.data_dict.keys():
            masks_list = list(self.data_dict[char].keys())
            for mask in masks_list:
                srcs_list = list(self.data_dict[char][mask].keys())
                for src in srcs_list:
                    fields_list = list(self.data_dict[char][mask][src].keys())
                    for field in fields_list:
                        if len(self.data_dict[char][mask][src][field].keys()) == 0:
                            del self.data_dict[char][mask][src][field]
                            logging.warning('Deleted %s from %s' % (field, '_'.join([char, mask, src])))

                    if src in self.data_dict[char][mask].keys() and len(self.data_dict[char][mask][src].keys()) == 0:
                        del self.data_dict[char][mask][src]
                        logging.warning('Deleted %s from %s' % (src, '_'.join([char, mask])))

                if len(self.data_dict[char][mask].keys()) == 0:
                    del self.data_dict[char][mask]
                    logging.warning('Deleted %s from %s' % (mask, '_'.join([char])))
        logging.info('Data dict verified.')
        return

    def save_data_dict(self, data=None, output_file=None):
        if data is None:
            data = self.data_dict
        if output_file is None:
            output_file = self.dataset_file
        if not output_file.endswith('.npy'):
            logging.warning('Output file %s must end with ".npy"' % output_file)
            output_file = output_file.replace(".", "") + ".npy"
        np.save(output_file, data)
        logging.info('Saved output file %s' % output_file)
        return

    def squeeze_data_dict(self, save_file=None):
        if save_file is None:
            logging.error('Please provide filename for saving the data')
            return
        if len(self.data_dict.keys()) == 0:
            logging.warning('Empty data_dict. Aborting squeeze data process..')
            return

        squeezed_data = {}
        for char in self.data_dict.keys():
            if char not in squeezed_data.keys():
                squeezed_data[char] = {}

            for mask in self.data_dict[char].keys():
                logging.debug('Processing [%s][%s]' % (char, mask))
                if mask not in squeezed_data.keys():
                    squeezed_data[char][mask] = {}

                for src in self.data_dict[char][mask].keys():
                    if src not in squeezed_data.keys():
                        squeezed_data[char][mask][src] = {}

                    for field in self.data_dict[char][mask][src].keys():
                        if field not in squeezed_data.keys():
                            squeezed_data[char][mask][src][field] = {}

                        for key in self.data_dict[char][mask][src][field].keys():
                            if key in self.relevant_keys:
                                squeezed_data[char][mask][src][field][key] = \
                                    self.data_dict[char][mask][src][field][key]
        self.save_data_dict(squeezed_data, os.path.join(self.output_dir, save_file))
        return

```


## Prints Arguments Summary
```python
def print_args_summary(args):
    print('**************************************************')
    print('* Fonts-Automation Args Summary                  *')
    print('**************************************************')
    print('* General Configurations:')
    print('* Model file: %s' % args.model_file)
    print('* Data directory: %s' % args.save_dir_path)
    print('* Learned Data filename: %s' % args.dataset_filename)
    print('* Squeezed Data filename: %s' % args.squeezed_dataset_filename)
    print('* Debug mode: %r' % args.debug)
    print('-------------------------')
    filters_args = np.array([args.cert, args.mask, args.src, args.field, args.char])
    filters_arr = filters_args != None
    if np.any(filters_arr):
        print('* Activated filters options:')
        print('* %s' % ('\n* '.join([filters_args[idx] for idx, x in enumerate(filters_arr) if x])))
        print('-------------------------')
    print('* Learning options flags:')
    print('* Reset entire char data: %r' % args.reset_data_dict)
    print('* Skip existed masks in data: %r' % args.skip_existed_mask)
    print('* Learn mask from scratch: %r' % args.ignore_mask_reset)
    print('* Augment data action: %r' % args.augment)
    print('* Apply short augmentations (activated only when `--augment` is on): %r' % args.short_augment)
    print('* Use a looser threshold rate: %r' % args.run_permissive_th)
    print('-------------------------')
    print('* CSV Data sources:')
    print('* CSV data directory: %s' % args.csv_data_dir_path)
    print('* CSV data filename: %s' % args.csv_data_filename)
    if args.second_dir_src is not None and args.second_csv_src is not None:
        print('* Secondary CSV data directory: %s' % args.second_dir_src)
        print('* Secondary CSV data filename: %s' % args.second_csv_src)
    print('**************************************************')
    return
    
```

```python
def args_parse():
    parser = argparse.ArgumentParser(description='Fonts Automation Script')
    # General configurations:
    parser.add_argument('--model_file', default=r'models\fonts_all_vector_v3.h5', help='file path for the fonts nn model')
    parser.add_argument('--save_dir_path', default='data_dir', help='the directory in which the dataset files will be saved in')
    parser.add_argument('--dataset_filename', default=r"D:\DeepTrainingData\fonts_dataset\fonts_dataset.npy", help='dataset filename')
    parser.add_argument('--squeezed_dataset_filename', default=r'D:\DeepTrainingData\fonts_dataset\squeezed_dataset.npy', help='squeezed dataset filename')
    parser.add_argument('--debug', action='store_true', help='activate debug mode. default=False')
```

## CSV Data filter options:
Filtering will help to view the required data with more specific options

```python
    parser.add_argument('--cert', default=None, help='filter csv data by a unique cert')
    parser.add_argument('--mask', default=None, help='filter csv data by a unique mask')
    parser.add_argument('--src', default=None, help='filter csv data by a unique source (Mrz/Viz)')
    parser.add_argument('--field', default=None, help='filter csv data by a unique field')
    parser.add_argument('--char', default=None, help='filter csv data by a unique char')
```

## Learning process options:
Adding Arguments, which is what we use to specify which command-line options the program is willing to accept.
```python
    parser.add_argument('--reset_data_dict', action='store_true', help='whether to reset the whole dataset for a specific char (all chars if not filtered). default=False')
    parser.add_argument('--skip_existed_mask', action='store_true', help='skip masks that already existed in data. default=False')
    parser.add_argument('--ignore_mask_reset', action='store_false', help='whether to add a learn data to an existed mask. default=True')
    parser.add_argument('--augment', action='store_true', help='add augmentations to generalize the data. default=False')
    parser.add_argument('--short_augment', action='store_true', help='depends on `--augment` flag, enables short augmentations option. default=False')
    parser.add_argument('--run_permissive_th', action='store_true', help='in case you wish the thresholds decision would be lower. default=False')
```


## CSV data details:
```python
    parser.add_argument('--csv_data_dir_path', default=r'C:\DeepTrainingData\fonts_training_data\Init_Dataset')
    parser.add_argument('--csv_data_filename', default='FontReplacementCropCharsSamples_Train_Cleaned.csv')
    parser.add_argument('--second_dir_src', default=None, help='seconds csv data dir to merge with the first one')
    parser.add_argument('--second_csv_src', default=None, help='seconds csv data filename to merge with the first one')
    args = parser.parse_args()
    print_args_summary(args)
    return args
```

if __name__ == '__main__':
    args = args_parse()

    csv_data_dir = verify_dir(args.csv_data_dir_path)
    csv_data_file = verify_file(os.path.join(csv_data_dir, args.csv_data_filename))

    fonts_handler = FontsHandler(debug=args.debug, dataset_file=args.dataset_filename)
    # Loading data and filtering according to requirements:
    csv_data = fonts_handler.load_data(  # [cert, mask, src, field, char, second_dir_src, second_csv_src]
        csv_data_dir, csv_data_file,
        cert=args.cert,
        mask=args.mask,
        src=args.src,
        field=args.field,
        char=args.char,
        second_dir_src=args.second_dir_src,
        second_csv_src=args.second_csv_src
    )

    # Learn the uploaded data:
    fonts_handler.learn_data(  
# [reset_dict, skip_existed_mask, reset_mask_data, augment, short_augment, permissive_th]
        csv_data,
        reset_dict=args.reset_data_dict,
        skip_existed_mask=args.skip_existed_mask,
        reset_mask_data=args.ignore_mask_reset,
        augment=args.augment,
        short_augment=args.short_augment,
        permissive_th=args.run_permissive_th
    )
```

## Verify the learned data:


fonts_handler.verify_data_dict()

    # Save the learned data:
    fonts_handler.save_data_dict()
    # Squeeze and save the learned data: (for service use)
    fonts_handler.squeeze_data_dict(save_file=args.squeezed_dataset_filename)
    print('done.')
```