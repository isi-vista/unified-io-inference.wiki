Welcome to the unified-io-inference wiki!


### TODO:
 * Develop iterative approach to object detection and captioning.
 * Gather text results from a variety of VQA prompts, including captioning and categorization.  
   * Captioning: "What does the image describe ?"
   * Categorize: "What is in this image ?" 
   * Test others including "What is happening in the image ?", "Describe the scene.", "List the objects.", 
 * Parse text answers using spacy
   * Identify parts of speech
   * Collect noun-phrases ("soccer player", "police officer", etc.)
   * Collect template of noun-phrases, including possibly "person sitting down", " 
 * Use refexp(...) to find bounding boxes of noun-phrases
   * refexp can find bounding boxes but sometimes fails, in need of error handling
   * refexp can also return `<extra_id_[N]>` tokens and plain text tokens ("person", "fire", etc.)
 * Submit customized captioning prompts:
   * "Describe the scene, including the soccer player."
   *  tbd.