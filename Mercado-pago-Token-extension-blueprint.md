Welcome to the gym_management wiki!

Claro! A versão 16 do Odoo introduziu algumas mudanças na arquitetura dos módulos de pagamento, incluindo a substituição do modelo payment.acquirer por payment.provider . Além disso, a tokenização de pagamentos foi aprimorada, permitindo que os clientes salvem seus dados de pagamento para transações futuras de forma segura.
Abaixo, apresento um exemplo de módulo personalizado para Odoo 16 que estende o módulo payment_mercadopago para adicionar suporte à tokenização de cartões de crédito.

Estrutura do Módulo
payment_mercadopago_token/
├── __init__.py
├── __manifest__.py
├── models/
│   ├── __init__.py
│   └── provider.py
└── controllers/
    ├── __init__.py
    └── token.py
Arquivo: __manifest__.py
{
    'name': 'Mercado Pago Tokenization Extension',
    'version': '16.0.1.0.0',
    'category': 'Payment',
    'summary': 'Enable tokenization for Mercado Pago',
    'depends': ['payment_mercadopago', 'payment_token'],
    'data': [
        # Outros arquivos de dados, como views, security, etc.
    ],
    'assets': {
        'web.assets_frontend': [
            'payment_mercadopago_token/static/src/js/mercadopago_token.js',
        ],
    },
    'installable': True,
    'license': 'LGPL-3',
}
Arquivo: models/provider.py
from odoo import models, fields, api
import logging

_logger = logging.getLogger(__name__)

class PaymentProvider(models.Model):
    _inherit = 'payment.provider'

    mercado_pago_public_key = fields.Char(
        string="Mercado Pago Public Key",
        groups='base.group_system',
        help="Public key for token capture"
    )

    @api.model
    def _compute_feature_support_fields(self):
        super()._compute_feature_support_fields()
        mp = self.filtered(lambda p: p.provider == 'mercado_pago')
        if mp:
            mp.write({
                'support_tokenization': True,
                'show_allow_tokenization': True,
            })

    def create_payment_token(self, partner, payment_data):
        return self.env['payment.token'].create({
            'name': f"MP •••• {payment_data.get('last4')}",
            'acquirer_id': self.id,
            'partner_id': partner.id,
            'provider_ref': payment_data.get('card_id') or payment_data.get('token'),
            'verified': True,
        })
Arquivo: controllers/token.py
from odoo import http
from odoo.http import request
import logging

_logger = logging.getLogger(__name__)

class MercadoPagoTokenController(http.Controller):

    @http.route(['/payment/mercadopago/tokenize'], type='json', auth='user', csrf=False)
    def tokenize(self, **post):
        partner = request.env.user.partner_id
        acquirer = request.env['payment.provider'].search([
            ('provider', '=', 'mercado_pago'),
            ('company_id', '=', request.env.company.id)
        ], limit=1)
        if not acquirer:
            return {'error': 'Mercado Pago acquirer not found.'}

        payment_data = {
            'token': post.get('token'),
            'last4': post.get('last4'),
            'card_id': post.get('card_id'),
        }

        if not payment_data['token']:
            return {'error': 'Missing token.'}

        token = acquirer.sudo().create_payment_token(partner, payment_data)
        _logger.info(f"Created token {token.id} for partner {partner.id}")
        return {'token_id': token.id, 'message': 'Card saved successfully.'}
Snippet de Frontend (JS)
<script src="https://sdk.mercadopago.com/js/v2"></script>
<script>
  const mpPublicKey = "<t t-esc='mp_public_key'/>";
  const mp = new MercadoPago(mpPublicKey, { locale: "pt-BR" });

  mp.cardForm({
    autoMount: true,
    form: {
      id: "form-checkout",
      cardholderName: { id: "form-checkout__cardholderName", placeholder: "Nome do titular" },
      cardholderEmail: { id: "form-checkout__cardholderEmail", placeholder: "Email" },
      cardNumber: { id: "form-checkout__cardNumber", placeholder: "Número do cartão" },
      cardExpirationMonth: { id: "form-checkout__cardExpirationMonth", placeholder: "Mês de validade" },
      cardExpirationYear: { id: "form-checkout__cardExpirationYear", placeholder: "Ano de validade" },
      securityCode: { id: "form-checkout__securityCode", placeholder: "Código de segurança" },
      installments: { id: "form-checkout__installments", placeholder: "Parcelas" },
      identificationType: { id: "form-checkout__identificationType", placeholder: "Tipo de documento" },
      identificationNumber: { id: "form-checkout__identificationNumber", placeholder: "Número do documento" },
      issuer: { id: "form-checkout__issuer", placeholder: "Banco emissor" },
    },
    callbacks: {
      onSubmit: event => {
        event.preventDefault();
        cardForm.createCardToken().then(({ id, last_four_digits }) => {
          fetch('/payment/mercadopago/tokenize', {
            method: 'POST',
            headers: {'Content-Type':'application/json'},
            body: JSON.stringify({ token: id, last4: last_four_digits, card_id: id })
          }).finally(() => document.getElementById('form-checkout').submit());
        });
      },
    },
  });
</script>
Fluxo de Tokenização
Frontend: O cliente preenche o formulário de pagamento no frontend, que utiliza o SDK do Mercado Pago para capturar os dados do cartão e gerar um token.
Backend: O token gerado é enviado para o backend do Odoo através de uma requisição JSON para o endpoint /payment/mercadopago/tokenize.
Armazenamento Seguro: O backend cria um token de pagamento no modelo payment.token, armazenando de forma segura as informações necessárias para transações futuras.
Utilização: Em transações futuras, o token armazenado pode ser utilizado para realizar pagamentos sem a necessidade de inserir novamente os dados do cartão.
