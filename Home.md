config.xml for models 
    <global>
        <blocks type="magecom_first/test" template ="magecom/my/first.phtml">
            <magecom_first>
                <class>Magecom_First_Block</class>
                    </magecom_first>
        </blocks>

        <models>
            <magecom_first>
                <class>Magecom_First_Model</class>
                <resourceModel>magecom_first_resource</resourceModel>
            </magecom_first>


        <magecom_first_resource>
            <class>Magecom_First_Model_Resource</class>
            <entities>
                <posts>
                    <table>magecom_first_post</table>
                </posts>
            </entities>
        </magecom_first_resource>

        </models>

        <resources>
            <magecom_first_setup>
                <setup>
                    <module>Magecom_First</module>
                </setup>
            </magecom_first_setup>
        </resources>

    </global>

Model Posts 
<?php

class Magecom_First_Model_Posts extends Mage_Core_Model_Abstract
{
    protected function _construct()
    {
    $this->_init('magecom_first/posts');
    }
}
Model Resource 
<?php

class Magecom_First_Model_Resource_Posts extends Mage_Core_Model_Resource_Db_Abstract
{
    protected function _construct()
    {
    $this->_init('magecom_first/posts', 'post_id');
    }
}
install script 

<?php


$installer = $this;
$installer->startSetup();
$table = $installer->getConnection()->newTable($installer->getTable('magecom_first/posts'))
        ->addColumn(
            'id', Varien_Db_Ddl_Table::TYPE_INTEGER, null, array(
            'unsigned' => true,
            'nullable' => false,
            'primary' => true,
            'identity' => true,
        ), 'Primary Key'
        )
        ->addColumn(
            'content', Varien_Db_Ddl_Table::TYPE_TEXT, null, array(
            'nullable' => false,
        ), 'Post Content'
        )
        ->addColumn(
            'title', Varien_Db_Ddl_Table::TYPE_VARCHAR, null, array(
            'nullable' => false,
        ), 'Post Title'
        )
        ->setComment('My first table in the db magento');

$installer->getConnection()->createTable($table);
$installer->endSetup();