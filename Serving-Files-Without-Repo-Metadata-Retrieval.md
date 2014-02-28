Currently, our files are served by a simple controller which loads the object from the repository to access file metadata, and then streams the datastream data to the client:

https://github.com/ucsdlib/damspas/blob/develop/app/controllers/file_controller.rb

All of the metadata required for serving the file is (or could be) indexed in Solr.  Can we construct the object from Solr, and only need to use the repository for the datastream content?  If we load an object using ActiveFedora::Base.load_instance_from_solr() and then retrieve a datastream's content, do we avoid repository calls?