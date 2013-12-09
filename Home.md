Welcome to the FireGento PDF wiki! Until now, this page is just a place for random FAQs. It would be great to have a good structured documentation here - feel free to contribute!

## How Can I Add Notes to the PDFs?
You can define custom notes for invoices, shipments and credit memos under System - Configuration - Sales PDF - Invoice/Shipment/Credit Memo - Note. You can also add notes programmatically:

### How Can I Add Notes to the PDFs Programmatically?
In your module's `config.xml`, you define an observer on the event `firegento_pdf_invoice_insert_note`, `firegento_pdf_shipment_insert_note` or `firegento_pdf_creditmemo_insert_note` respectively. Example:

    <firegento_pdf_invoice_insert_note>
        <observers>
            <namespace_module>
                <class>namespace_module/observer</class>
                <method>addMyFunkyNote</method>
            </namespace_module>
        </observers>
    </firegento_pdf_invoice_insert_note>

Then you create your `Module/Observer.php` file with the following code:

    <?php
    class Namespace_Module_Observer
    {
    
        /**
         * Add my super funky note
         *
         * @param  Varien_Event_Observer $observer observer object
         *
         * @return $this
         */
        public function addMyFunkyNote(Varien_Event_Observer $observer)
        {
            $result = $observer->getResult();
            $notes = $result->getNotes();
            $notes[] = 'My super funky note';
            $result->setNotes($notes);
            return $this;
        }
    
    }

That's it to add your super funky note to one of the PDFs!