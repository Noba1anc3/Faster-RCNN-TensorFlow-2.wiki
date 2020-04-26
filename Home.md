## train_model.py

assert tf.__version__.startswith('2.')  
img_mean = (123.675, 116.28, 103.53)

## dataset/coco.py

if subset not in ['train', 'val']:  
    raise AssertionError('subset must be "train" or "val".')

self.cat2label = {  
    cat_id: i + 1  
    for i, cat_id in enumerate(self.cat_ids)  
}

all_img_ids = list(set([_['image_id'] for _ in self.coco.anns.values()]))

gt_bboxes = np.array(gt_bboxes, dtype=np.float32)  
gt_bboxes_ignore = np.zeros((0, 4), dtype=np.float32)  

ann = dict(  
    bboxes=gt_bboxes,   
    labels=gt_labels,   
    bboxes_ignore=gt_bboxes_ignore  
)

## core/anchor/anchor_generator.py

anchors = tf.stop_gradient(anchors)

scales, ratios = tf.meshgrid([float(scale)], ratios)

valid_flags = tf.where(y_center <= img_shape[0], valid_flags, zeros)

## detection/models/rpn_heads/rpn_head.py

valid_flags = tf.cast(valid_flags, tf.bool)  

rpn_probs = tf.boolean_mask(rpn_probs, valid_flags)  

ix = tf.nn.top_k(rpn_probs, pre_nms_limit, sorted=True).indices  

proposals = tf.gather(proposals, indices)  # [2000, 4]

## detection/bbox/transforms.py

result = tf.stack([y1, x1, y2, x2], axis=1)  

y1, x1, y2, x2 = tf.split(box, 4, axis=1)  

y1 = tf.maximum(tf.minimum(y1, wy2), wy1)  
x1 = tf.maximum(tf.minimum(x1, wx2), wx1)

## detection/core/anchor/anchor_target.py

target_matchs = tf.where(anchor_iou_max >= self.pos_iou_thr,  
    tf.ones(anchors.shape[0], dtype=tf.int32), target_matchs)

