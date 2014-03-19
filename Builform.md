$form = new Take_Form_Search();

$form->setStep('mine');

$data = array(
   'course' => $row['id'],
   'marker__id' => $lu['id'],
);

$form->build($data);

$conditions = $form->buildSearchConditions();

$conditions['total'] = 1;

$dao = Dano_Node_Take::getInstance();

$r = $dao->findNode($conditions, true);

=> $list = $r['result'];
